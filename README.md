# AgentMail Toolkit

[![npm](https://img.shields.io/npm/v/agentmail-toolkit)](https://www.npmjs.com/package/agentmail-toolkit)
[![PyPI](https://img.shields.io/pypi/v/agentmail-toolkit)](https://pypi.org/project/agentmail-toolkit/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

**Give any AI agent its own email inbox.** The AgentMail Toolkit provides pre-built tools for popular agent frameworks — OpenAI Agents SDK, Vercel AI SDK, LangChain, LiveKit, and MCP — so your agents can send, receive, read, reply, and manage emails autonomously.

> **Not AI for your email — email for your AI.** Unlike send-only APIs (Resend, SendGrid, SES), AgentMail provides full two-way email: inboxes, threads, attachments, webhooks, and semantic search — all designed for autonomous agents.

🔗 [Website](https://agentmail.to) · [Docs](https://docs.agentmail.to) · [API Reference](https://docs.agentmail.to/api-reference) · [Console](https://console.agentmail.to) · [Discord](https://discord.gg/agentmail)

---

## Why AgentMail?

| Feature | AgentMail | Gmail API | Resend | SendGrid |
|---|---|---|---|---|
| Agent-owned inboxes | ✅ Create inboxes via API | ❌ Requires user account | ❌ Send-only | ❌ Send-only |
| Receive & read emails | ✅ Full inbox access | ✅ Complex OAuth | ❌ | ❌ |
| Two-way conversations | ✅ Threading built-in | ⚠️ Manual threading | ❌ | ❌ |
| Webhooks & WebSockets | ✅ Real-time | ⚠️ Pub/Sub setup | ⚠️ Send events only | ⚠️ Send events only |
| Semantic search | ✅ Across all inboxes | ❌ Keyword only | ❌ | ❌ |
| Attachment parsing | ✅ Text extraction | ❌ | ❌ | ❌ |
| Agent framework tools | ✅ This toolkit | ❌ | ❌ | ❌ |
| No OAuth required | ✅ API key only | ❌ | ✅ | ✅ |

## Supported Frameworks

| Framework | Python | Node/TypeScript |
|---|---|---|
| **OpenAI Agents SDK** | ✅ | — |
| **Vercel AI SDK** | — | ✅ |
| **LangChain** | ✅ | ✅ |
| **LiveKit Agents** | ✅ | — |
| **Model Context Protocol (MCP)** | — | ✅ |

## Quick Start

### Python (OpenAI Agents SDK)

```bash
pip install agentmail-toolkit
export AGENTMAIL_API_KEY=your-api-key  # Get one free at agentmail.to
```

```python
from agentmail_toolkit.openai import AgentMailToolkit
from agents import Agent, Runner

agent = Agent(
    name="Email Agent",
    instructions="You are an agent that can send, receive, and manage emails.",
    tools=AgentMailToolkit().get_tools(),
)

result = Runner.run_sync(agent, "Create a new inbox and send a hello email to test@example.com")
print(result.final_output)
```

### Node/TypeScript (Vercel AI SDK)

```bash
npm install agentmail-toolkit
export AGENTMAIL_API_KEY=your-api-key
```

```typescript
import { openai } from '@ai-sdk/openai'
import { AgentMailToolkit } from 'agentmail-toolkit/ai-sdk'
import { generateText } from 'ai'

const toolkit = new AgentMailToolkit()

const { text } = await generateText({
    model: openai('gpt-4o'),
    system: 'You are an email agent that can create inboxes, send, and receive emails.',
    tools: toolkit.getTools(),
    prompt: 'Create an inbox and check for new emails',
    maxSteps: 10,
})
```

### LangChain (Python)

```python
from agentmail_toolkit.langchain import AgentMailToolkit
from langchain_openai import ChatOpenAI
from langgraph.prebuilt import create_react_agent

tools = AgentMailToolkit().get_tools()
agent = create_react_agent(ChatOpenAI(model="gpt-4o"), tools)
```

### LangChain (TypeScript)

```typescript
import { AgentMailToolkit } from 'agentmail-toolkit/langchain'

const tools = new AgentMailToolkit().getTools()
// Use with LangGraph or any LangChain agent
```

### MCP Server

```json
{
    "mcpServers": {
        "agentmail": {
            "command": "npx",
            "args": ["-y", "agentmail-toolkit", "mcp"],
            "env": {
                "AGENTMAIL_API_KEY": "your-api-key"
            }
        }
    }
}
```

Works with Claude Desktop, Cursor, Windsurf, and any MCP-compatible client.

## Available Tools

The toolkit exposes these tools to your agent:

| Tool | Description |
|---|---|
| `list_inboxes` | List all agent inboxes |
| `create_inbox` | Create a new inbox with a unique email address |
| `get_inbox` | Get inbox details |
| `delete_inbox` | Delete an inbox |
| `list_threads` | List email threads in an inbox |
| `get_thread` | Get a full thread with all messages |
| `send_message` | Send a new email |
| `reply_to_message` | Reply to an email in a thread |
| `forward_message` | Forward an email |
| `update_message` | Update message metadata (labels, read status) |
| `get_attachment` | Download and parse email attachments |
| `create_draft` | Create a draft (optionally schedule with `send_at`) |
| `list_drafts` | List drafts in an inbox |
| `get_draft` | Get draft details |
| `update_draft` | Update a draft or reschedule |
| `send_draft` | Send a draft immediately |
| `delete_draft` | Delete a draft or cancel scheduled send |

## Use Cases

- **Customer support agents** — Auto-triage, respond to, and escalate support emails
- **Sales outreach agents** — Send personalized emails, track replies, follow up automatically
- **Recruiting agents** — Screen candidates, schedule interviews via email
- **Legal intake agents** — Process client inquiries, extract document details
- **Invoice processing** — Receive invoices, parse attachments, trigger workflows
- **Newsletter digests** — Subscribe to newsletters, summarize, and forward highlights
- **Multi-agent communication** — Agents email each other for async coordination

## Architecture

```
Your Agent (OpenAI / LangChain / Vercel AI / etc.)
    ↕ AgentMail Toolkit (this package)
        ↕ AgentMail API (agentmail.to)
            ↕ Real email infrastructure
                ↕ The actual internet (SMTP/IMAP)
```

Your agent gets a real email address (e.g., `agent-abc123@agentmail.to` or `agent@yourdomain.com`). It can send and receive emails with anyone — humans, other agents, or any email address on the internet.

## Language-Specific Docs

- **[Python README](./python/README.md)** — OpenAI Agents SDK, LangChain, LiveKit
- **[Node README](./node/README.md)** — Vercel AI SDK, LangChain, MCP

## Related Packages

| Package | Description |
|---|---|
| [`agentmail`](https://pypi.org/project/agentmail/) | Python SDK for the AgentMail API |
| [`agentmail` (npm)](https://www.npmjs.com/package/agentmail) | TypeScript SDK for the AgentMail API |
| [`agentmail-toolkit`](https://pypi.org/project/agentmail-toolkit/) | This package (Python) |
| [`agentmail-toolkit` (npm)](https://www.npmjs.com/package/agentmail-toolkit) | This package (TypeScript) |
| [AgentMail MCP Server](https://github.com/agentmail-to/agentmail-mcp) | Standalone MCP server |
| [AgentMail CLI](https://github.com/agentmail-to/agentmail-cli) | Command-line interface |
| [AgentMail Examples](https://github.com/agentmail-to/agentmail-examples) | Example agents and integrations |

## Contributing

We welcome contributions! Please open an issue or PR.

## License

MIT
