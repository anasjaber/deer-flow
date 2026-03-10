# DeerFlowClient Manual

Complete reference for `DeerFlowClient` — the embedded Python client that provides direct in-process access to all DeerFlow capabilities without HTTP services.

## Table of Contents

- [Quick Start](#quick-start)
- [Installation & Import](#installation--import)
- [Client Initialization](#client-initialization)
  - [Default Configuration](#default-configuration)
  - [Custom Parameters](#custom-parameters)
  - [Custom Config Path](#custom-config-path)
  - [Checkpointer for Multi-Turn Conversations](#checkpointer-for-multi-turn-conversations)
- [Conversation API](#conversation-api)
  - [chat() — Synchronous Messaging](#chat--synchronous-messaging)
  - [stream() — Streaming Events](#stream--streaming-events)
  - [StreamEvent Types](#streamevent-types)
  - [Per-Call Overrides](#per-call-overrides)
  - [Multi-Turn Conversations](#multi-turn-conversations)
- [Tool Use & Tool Chains](#tool-use--tool-chains)
  - [Single Tool Call](#single-tool-call)
  - [Multi-Tool Chains](#multi-tool-chains)
  - [Concurrent Tool Calls](#concurrent-tool-calls)
- [Model Management](#model-management)
  - [list_models()](#list_models)
  - [get_model()](#get_model)
- [Skills Management](#skills-management)
  - [list_skills()](#list_skills)
  - [get_skill()](#get_skill)
  - [update_skill()](#update_skill)
  - [install_skill()](#install_skill)
  - [Full Skill Lifecycle](#full-skill-lifecycle)
- [MCP Configuration](#mcp-configuration)
  - [get_mcp_config()](#get_mcp_config)
  - [update_mcp_config()](#update_mcp_config)
- [Memory System](#memory-system)
  - [get_memory()](#get_memory)
  - [reload_memory()](#reload_memory)
  - [get_memory_config()](#get_memory_config)
  - [get_memory_status()](#get_memory_status)
  - [Full Memory Lifecycle](#full-memory-lifecycle)
- [File Uploads](#file-uploads)
  - [upload_files()](#upload_files)
  - [list_uploads()](#list_uploads)
  - [delete_upload()](#delete_upload)
  - [Upload Lifecycle](#upload-lifecycle)
  - [Document Conversion](#document-conversion)
- [Artifacts](#artifacts)
  - [get_artifact()](#get_artifact)
  - [Upload Then Read Artifact](#upload-then-read-artifact)
- [Agent Lifecycle](#agent-lifecycle)
  - [Lazy Agent Creation](#lazy-agent-creation)
  - [Automatic Rebuild on Config Change](#automatic-rebuild-on-config-change)
  - [reset_agent()](#reset_agent)
  - [Config Changes That Invalidate the Agent](#config-changes-that-invalidate-the-agent)
- [Thread Isolation](#thread-isolation)
- [Error Handling](#error-handling)
- [Gateway API Conformance](#gateway-api-conformance)
- [Running Tests](#running-tests)

---

## Quick Start

```python
from src.client import DeerFlowClient

client = DeerFlowClient()

# Simple one-shot conversation
response = client.chat("What is 7 * 8? Reply with just the number.")
print(response)  # "56"

# Streaming conversation
for event in client.stream("Say hi in one word."):
    print(event.type, event.data)

# Configuration queries
print(client.list_models())
print(client.list_skills())
```

## Installation & Import

The client lives in the backend source tree. No additional HTTP services are required.

```python
from src.client import DeerFlowClient, StreamEvent
```

`DeerFlowClient` imports the same `src/` modules that LangGraph Server and Gateway API use. It shares the same config files (`config.yaml`, `extensions_config.json`) and data directories.

## Client Initialization

### Default Configuration

```python
client = DeerFlowClient()
```

Default parameter values:
| Parameter | Default | Description |
|-----------|---------|-------------|
| `config_path` | `None` | Uses default config.yaml resolution |
| `checkpointer` | `None` | No state persistence between calls |
| `model_name` | `None` | Uses the first model from config |
| `thinking_enabled` | `True` | Enable model's extended thinking |
| `subagent_enabled` | `False` | Disable subagent delegation |
| `plan_mode` | `False` | Disable TodoList middleware |

### Custom Parameters

```python
client = DeerFlowClient(
    model_name="gpt-4",
    thinking_enabled=False,
    subagent_enabled=True,
    plan_mode=True,
)
```

### Custom Config Path

```python
client = DeerFlowClient(config_path="/path/to/custom/config.yaml")
```

This calls `reload_app_config()` with the provided path before loading the configuration.

### Checkpointer for Multi-Turn Conversations

Without a checkpointer, each `stream()`/`chat()` call is stateless — `thread_id` is only used for file isolation (uploads/artifacts).

```python
from langgraph.checkpoint.memory import MemorySaver

checkpointer = MemorySaver()
client = DeerFlowClient(checkpointer=checkpointer)

# Now multi-turn conversations on the same thread_id preserve context
r1 = client.chat("My name is Alice.", thread_id="session-1")
r2 = client.chat("What is my name?", thread_id="session-1")
# r2 will know the name is Alice
```

## Conversation API

### chat() — Synchronous Messaging

Returns the **last** AI text response from a conversation turn. Intermediate text segments are discarded.

```python
response = client.chat("Reply with exactly: HELLO")
# response is a non-empty string

response = client.chat("What is 7 * 8? Reply with just the number.")
# "56" will be in the response
```

If no AI message is produced, returns an empty string:

```python
response = client.chat("...")
# response == "" if no AI response was generated
```

### stream() — Streaming Events

Yields `StreamEvent` objects incrementally as the agent processes the request.

```python
from src.client import StreamEvent

events = list(client.stream("Say hi in one word."))

for event in events:
    assert isinstance(event, StreamEvent)
    print(f"[{event.type}] {event.data}")
```

A typical stream produces events in this order:
1. `"messages-tuple"` — per-message updates (AI text, tool calls, tool results)
2. `"values"` — full state snapshot after each chunk
3. `"end"` — final event, always last

### StreamEvent Types

| Type | Data Contents | Description |
|------|--------------|-------------|
| `"values"` | `{"title": str\|None, "messages": [...], "artifacts": [...]}` | Full state snapshot |
| `"messages-tuple"` | `{"type": "ai", "content": str, "id": str}` | AI text message |
| `"messages-tuple"` | `{"type": "ai", "content": "", "id": str, "tool_calls": [...]}` | AI tool call request |
| `"messages-tuple"` | `{"type": "tool", "content": str, "name": str, "tool_call_id": str, "id": str}` | Tool execution result |
| `"end"` | `{}` | Stream finished |

**Message deduplication:** Messages with the same `id` are only emitted once, even if they appear in multiple state chunks.

**List content blocks:** If the AI model returns content as a list of blocks (e.g., with `thinking` blocks), the client extracts only `text` blocks:

```python
# AI returns: [{"type": "thinking", "thinking": "hmm"}, {"type": "text", "text": "result"}]
# Client emits: content = "result"
```

**Auto-generated thread_id:** If `thread_id` is not provided, one is generated automatically:

```python
events = list(client.stream("hi"))  # thread_id auto-generated
assert events[-1].type == "end"
```

### Per-Call Overrides

Override client defaults on individual calls:

```python
# Override thinking on a specific call
response = client.chat(
    "Say OK.",
    thinking_enabled=False,
)

# Override model on a specific stream call
events = list(client.stream(
    "hi",
    thread_id="t1",
    model_name="other-model",
))
```

Available overrides: `model_name`, `thinking_enabled`, `plan_mode`, `subagent_enabled`, `recursion_limit`.

### Multi-Turn Conversations

Without a checkpointer, each call is independent:

```python
r1 = client.chat("who are you?", thread_id="thread-multi")
r2 = client.chat("what language?", thread_id="thread-multi")
# Each call is stateless — r2 does not have context from r1
```

With a checkpointer, context is preserved within the same thread.

## Tool Use & Tool Chains

### Single Tool Call

The agent automatically uses tools when appropriate. Stream events reveal the tool interaction:

```python
events = list(client.stream(
    "Use the bash tool to run: echo 'TEST_OK'. Then tell me the output."
))

# Filter event types
mt_events = [e for e in events if e.type == "messages-tuple"]
tc_events = [e for e in mt_events if e.data.get("type") == "ai" and "tool_calls" in e.data]
tr_events = [e for e in mt_events if e.data.get("type") == "tool"]
ai_events = [e for e in mt_events if e.data.get("type") == "ai" and e.data.get("content")]

# Verify tool call
assert tc_events[0].data["tool_calls"][0]["name"] == "bash"

# Verify tool result
assert "TEST_OK" in tr_events[0].data["content"]
```

Available tools include `bash`, `ls`, `read_file`, `write_file`, `str_replace`, and any enabled MCP/community tools.

### Multi-Tool Chains

The agent chains tools in sequence (e.g., write a file then read it back):

```python
events = list(client.stream(
    "Step 1: Use write_file to write 'test_content' to /mnt/user-data/outputs/test.txt. "
    "Step 2: Use read_file to read that file back. "
    "Step 3: Tell me the content you read."
))

# Extract tool names used
tc_events = [e for e in events
             if e.type == "messages-tuple"
             and e.data.get("type") == "ai"
             and "tool_calls" in e.data]
tool_names = [tc.data["tool_calls"][0]["name"] for tc in tc_events]

assert "write_file" in tool_names
assert "read_file" in tool_names
```

### Concurrent Tool Calls

The agent can issue multiple tool calls in a single AI message:

```python
events = list(client.stream("Search for A, B, and run echo hi"))

tc_events = [e for e in events
             if e.type == "messages-tuple"
             and e.data.get("type") == "ai"
             and "tool_calls" in e.data]

# Multiple tool calls appear in one event
tool_calls = tc_events[0].data["tool_calls"]
# tool_calls might contain: [{"name": "web_search", ...}, {"name": "web_search", ...}, {"name": "bash", ...}]
```

## Model Management

### list_models()

Returns all configured models:

```python
result = client.list_models()
# {
#     "models": [
#         {
#             "name": "gpt-4",
#             "display_name": "GPT-4",
#             "description": "OpenAI GPT-4",
#             "supports_thinking": False,
#             "supports_reasoning_effort": False,
#         },
#         ...
#     ]
# }

for model in result["models"]:
    print(model["name"], model["supports_thinking"])
```

### get_model()

Get details of a specific model:

```python
model = client.get_model("gpt-4")
# {
#     "name": "gpt-4",
#     "display_name": "GPT-4",
#     "description": "OpenAI GPT-4",
#     "supports_thinking": True,
#     "supports_reasoning_effort": True,
# }

# Returns None if not found
assert client.get_model("nonexistent-model") is None
```

## Skills Management

### list_skills()

List all available skills:

```python
result = client.list_skills()
# {
#     "skills": [
#         {
#             "name": "web-search",
#             "description": "Search the web",
#             "license": "MIT",
#             "category": "public",
#             "enabled": True,
#         },
#         ...
#     ]
# }
```

Filter to only enabled skills:

```python
result = client.list_skills(enabled_only=True)
```

### get_skill()

Get a specific skill by name:

```python
skill = client.get_skill("web-search")
# {"name": "web-search", "description": "Search the web", "license": "MIT", "category": "public", "enabled": True}

# Returns None if not found
assert client.get_skill("nonexistent") is None
```

### update_skill()

Toggle a skill's enabled status:

```python
result = client.update_skill("web-search", enabled=False)
assert result["enabled"] is False
# The internal agent is automatically invalidated and will be recreated on the next call
```

Raises `ValueError` if the skill is not found:

```python
try:
    client.update_skill("nonexistent", enabled=True)
except ValueError as e:
    print(e)  # "Skill 'nonexistent' not found"
```

### install_skill()

Install a skill from a `.skill` archive (ZIP format):

```python
result = client.install_skill("/path/to/my-skill.skill")
# {"success": True, "skill_name": "my-skill", "message": "Skill 'my-skill' installed successfully"}
```

The `.skill` archive must:
- Have the `.skill` extension
- Be a valid ZIP file
- Contain a directory with a `SKILL.md` file (YAML frontmatter with `name`, `description`)
- Have a valid skill name (alphanumeric, hyphens, underscores)
- Not exceed 100MB when extracted

Error cases:

```python
# File not found
client.install_skill("/nonexistent/path.skill")  # raises FileNotFoundError

# Wrong extension
client.install_skill("/path/to/file.zip")  # raises ValueError: "File must have .skill extension"

# Skill already exists
client.install_skill("/path/to/existing.skill")  # raises ValueError: "Skill 'name' already exists"
```

### Full Skill Lifecycle

Install, discover, and toggle a skill:

```python
# 1. Install the skill
result = client.install_skill("/path/to/my-analyzer.skill")
assert result["success"] is True

# 2. List skills to find it
skills = client.list_skills()
assert any(s["name"] == "my-analyzer" for s in skills["skills"])

# 3. Disable it
toggled = client.update_skill("my-analyzer", enabled=False)
assert toggled["enabled"] is False
```

## MCP Configuration

### get_mcp_config()

Get MCP server configurations:

```python
result = client.get_mcp_config()
# {
#     "mcp_servers": {
#         "github": {"enabled": True, "type": "stdio", ...},
#         ...
#     }
# }
```

### update_mcp_config()

Update MCP server configurations. This writes to `extensions_config.json` and automatically invalidates the agent:

```python
result = client.update_mcp_config({
    "new-server": {"enabled": True, "type": "sse", "url": "http://localhost:3001/sse"}
})
# {"mcp_servers": {"new-server": {"enabled": True, "type": "sse", ...}}}

# The internal agent is automatically invalidated
```

## Memory System

### get_memory()

Get the current memory data:

```python
memory = client.get_memory()
# {
#     "version": "1.0",
#     "facts": [
#         {"id": "f1", "content": "User likes Python", "category": "preference", ...},
#     ],
#     "user": {...},
#     "history": {...},
# }
```

### reload_memory()

Force reload memory data from file, invalidating the cache:

```python
refreshed = client.reload_memory()
```

### get_memory_config()

Get memory system configuration:

```python
config = client.get_memory_config()
# {
#     "enabled": True,
#     "storage_path": ".deer-flow/memory.json",
#     "debounce_seconds": 30,
#     "max_facts": 100,
#     "fact_confidence_threshold": 0.7,
#     "injection_enabled": True,
#     "max_injection_tokens": 2000,
# }
```

### get_memory_status()

Get combined memory config and data:

```python
status = client.get_memory_status()
# {
#     "config": {"enabled": True, "max_facts": 100, ...},
#     "data": {"version": "1.0", "facts": [...], ...},
# }
```

### Full Memory Lifecycle

```python
# 1. Check current memory
mem = client.get_memory()
print(f"Current facts: {len(mem.get('facts', []))}")

# 2. Reload after external changes
refreshed = client.reload_memory()
print(f"Facts after reload: {len(refreshed.get('facts', []))}")

# 3. Get full status
status = client.get_memory_status()
print(f"Memory enabled: {status['config']['enabled']}")
print(f"Total facts: {len(status['data'].get('facts', []))}")
```

## File Uploads

### upload_files()

Upload local files into a thread's uploads directory:

```python
from pathlib import Path

result = client.upload_files("my-thread", [
    Path("/path/to/report.txt"),
    Path("/path/to/data.csv"),
])
# {
#     "success": True,
#     "files": [
#         {
#             "filename": "report.txt",
#             "size": "1234",
#             "path": "/absolute/path/to/uploaded/report.txt",
#             "virtual_path": "/mnt/user-data/uploads/report.txt",
#             "artifact_url": "/api/threads/my-thread/artifacts/mnt/user-data/uploads/report.txt",
#         },
#         ...
#     ],
#     "message": "Successfully uploaded 2 file(s)",
# }
```

Raises `FileNotFoundError` if any file does not exist. All files are validated before uploading to prevent partial uploads.

### list_uploads()

List files in a thread's uploads directory:

```python
result = client.list_uploads("my-thread")
# {
#     "files": [
#         {
#             "filename": "report.txt",
#             "size": "1234",
#             "path": "...",
#             "virtual_path": "/mnt/user-data/uploads/report.txt",
#             "artifact_url": "...",
#             "extension": ".txt",
#             "modified": 1234567890.0,
#         },
#     ],
#     "count": 1,
# }
```

### delete_upload()

Delete a file from a thread's uploads directory:

```python
result = client.delete_upload("my-thread", "report.txt")
# {"success": True, "message": "Deleted report.txt"}
```

Error cases:

```python
# File not found
client.delete_upload("thread-id", "nonexistent.txt")  # raises FileNotFoundError

# Path traversal blocked
client.delete_upload("thread-id", "../../etc/passwd")  # raises PermissionError
```

### Upload Lifecycle

Complete upload-list-delete workflow:

```python
from pathlib import Path

thread_id = "my-session"

# 1. Upload files
f1 = Path("/tmp/test_a.txt")
f2 = Path("/tmp/test_b.txt")
f1.write_text("content A")
f2.write_text("content B")

result = client.upload_files(thread_id, [f1, f2])
assert result["success"] is True
assert len(result["files"]) == 2

# 2. List uploaded files
listed = client.list_uploads(thread_id)
assert listed["count"] == 2

# 3. Delete one file
client.delete_upload(thread_id, "test_a.txt")

# 4. Verify deletion
remaining = client.list_uploads(thread_id)
assert remaining["count"] == 1
assert remaining["files"][0]["filename"] == "test_b.txt"

# 5. Delete the other
client.delete_upload(thread_id, "test_b.txt")
empty = client.list_uploads(thread_id)
assert empty["count"] == 0
assert empty["files"] == []
```

### Document Conversion

PDF, PPT, Excel, and Word files are automatically converted to Markdown on upload:

```python
result = client.upload_files("thread-id", [Path("/path/to/document.pdf")])
file_info = result["files"][0]

# If conversion succeeds, additional fields are present:
if "markdown_file" in file_info:
    print(file_info["markdown_file"])          # "document.md"
    print(file_info["markdown_virtual_path"])   # "/mnt/user-data/uploads/document.md"
    print(file_info["markdown_artifact_url"])    # "/api/threads/.../mnt/user-data/uploads/document.md"
```

If conversion fails, the original file is still uploaded without the markdown fields.

## Artifacts

### get_artifact()

Read an artifact file produced by the agent:

```python
content, mime_type = client.get_artifact("my-thread", "mnt/user-data/outputs/result.json")
# content: bytes
# mime_type: str (e.g., "application/json")

import json
data = json.loads(content)
print(data)  # {"status": "ok", ...}
```

Path must start with `mnt/user-data`:

```python
# Invalid path
client.get_artifact("t", "invalid/path")  # raises ValueError: "Path must start with /mnt/user-data"

# File not found
client.get_artifact("t", "mnt/user-data/outputs/nope.txt")  # raises FileNotFoundError

# Path traversal blocked
client.get_artifact("t", "mnt/user-data/../../../etc/passwd")  # raises PermissionError
```

### Upload Then Read Artifact

Complete workflow: upload a file, let the agent process it, then read the output artifact:

```python
import json
import uuid

thread_id = f"session-{uuid.uuid4().hex[:8]}"

# 1. Upload input file
client.upload_files(thread_id, [Path("/path/to/input.txt")])

# 2. Ask agent to process and write output
events = list(client.stream(
    'Use write_file to create /mnt/user-data/outputs/result.json '
    'with content: {"status": "ok"}',
    thread_id=thread_id,
))

# 3. Read the artifact
content, mime = client.get_artifact(thread_id, "mnt/user-data/outputs/result.json")
data = json.loads(content)
assert data["status"] == "ok"
assert "json" in mime
```

## Agent Lifecycle

### Lazy Agent Creation

The internal agent is created lazily on the first `stream()`/`chat()` call, not at initialization time:

```python
client = DeerFlowClient()
assert client._agent is None  # Agent not yet created

client.chat("hello")
# Agent is now created
```

### Automatic Rebuild on Config Change

The agent is automatically rebuilt when configuration-dependent parameters change between calls:

```python
# These trigger a rebuild:
list(client.stream("hi", model_name="gpt-4"))      # model_name = "gpt-4"
list(client.stream("hi", model_name="claude-3"))    # model_name changed → rebuild

# These reuse the same agent:
list(client.stream("hi", model_name="gpt-4"))       # same config
list(client.stream("hi", model_name="gpt-4"))       # same config → reused
```

The config key that determines rebuild is a tuple of: `(model_name, thinking_enabled, is_plan_mode, subagent_enabled)`.

### reset_agent()

Force the agent to be recreated on the next call. Use this after external changes (memory updates, skill installations) that should be reflected in the system prompt or tool set:

```python
client.reset_agent()
# Next stream()/chat() call will create a fresh agent
```

### Config Changes That Invalidate the Agent

Calling these methods automatically invalidates the cached agent:
- `update_mcp_config()` — MCP server changes affect available tools
- `update_skill()` — skill toggle affects the system prompt

```python
client.chat("hello")  # Agent created

client.update_mcp_config({"new-server": {...}})
# client._agent is now None — will be recreated on next call

client.chat("hello")  # Fresh agent with new MCP tools
```

## Thread Isolation

Files uploaded to one thread are not visible in another:

```python
client.upload_files("thread-a", [Path("/tmp/secret.txt")])

files_a = client.list_uploads("thread-a")
files_b = client.list_uploads("thread-b")

assert files_a["count"] == 1
assert files_b["count"] == 0  # thread-b has no files
```

Artifacts are similarly isolated:

```python
# thread-a has an artifact
content, _ = client.get_artifact("thread-a", "mnt/user-data/outputs/result.txt")
# OK

# thread-b does not
client.get_artifact("thread-b", "mnt/user-data/outputs/result.txt")
# raises FileNotFoundError
```

## Error Handling

The client raises standard Python exceptions for error conditions:

| Error | When | Example |
|-------|------|---------|
| `FileNotFoundError` | File/artifact not found | `upload_files()` with nonexistent file, `get_artifact()` missing file, `delete_upload()` missing file |
| `ValueError` | Invalid input | `get_artifact()` with bad path prefix, `install_skill()` wrong extension, `update_skill()` skill not found |
| `PermissionError` | Path traversal detected | `delete_upload("t", "../../etc/passwd")`, `get_artifact()` path traversal |
| `OSError` | Config file write failure | `update_mcp_config()`, `update_skill()` when config file is not writable |

```python
# FileNotFoundError
try:
    client.upload_files("t", ["/nonexistent/path/file.txt"])
except FileNotFoundError:
    print("File does not exist")

# ValueError
try:
    client.get_artifact("t", "invalid/path")
except ValueError:
    print("Path must start with /mnt/user-data")

# PermissionError
try:
    client.delete_upload("t", "../../etc/passwd")
except PermissionError:
    print("Path traversal blocked")
```

## Gateway API Conformance

All dict-returning client methods conform to the corresponding Gateway API Pydantic response models. This ensures that consumer code works identically in HTTP and embedded modes.

| Client Method | Gateway Response Model |
|--------------|----------------------|
| `list_models()` | `ModelsListResponse` |
| `get_model()` | `ModelResponse` |
| `list_skills()` | `SkillsListResponse` |
| `get_skill()` | `SkillResponse` |
| `install_skill()` | `SkillInstallResponse` |
| `get_mcp_config()` | `McpConfigResponse` |
| `update_mcp_config()` | `McpConfigResponse` |
| `upload_files()` | `UploadResponse` |
| `get_memory_config()` | `MemoryConfigResponse` |
| `get_memory_status()` | `MemoryStatusResponse` |

The conformance is validated by `TestGatewayConformance` in the unit test suite — if the Gateway adds a required field that the client doesn't provide, Pydantic raises `ValidationError` and CI catches the drift.

## Running Tests

### Unit Tests (mocked, no API credentials needed)

```bash
cd backend
PYTHONPATH=. uv run pytest tests/test_client.py -v
```

The unit test suite contains 77+ tests covering initialization, streaming, chat, tool chains, uploads, artifacts, memory, skills, MCP, thread isolation, agent lifecycle, edge cases, and Gateway conformance.

### Live Integration Tests (requires config.yaml with valid API credentials)

```bash
cd backend
PYTHONPATH=. uv run pytest tests/test_client_live.py -v -s
```

Live tests are automatically skipped in CI or when no `config.yaml` is found. They exercise the full stack with real API calls:

- **Basic chat** — model responds coherently
- **Streaming** — events arrive in correct order
- **Tool use** — agent calls `bash`, `ls`, and other tools
- **Multi-tool chains** — agent writes then reads files
- **File upload lifecycle** — upload, list, delete, verify
- **Configuration queries** — models, skills with real config
- **Artifact read** — agent writes, client reads back
- **Per-call overrides** — `thinking_enabled` override works
- **Error resilience** — nonexistent uploads, bad paths, path traversal blocked
