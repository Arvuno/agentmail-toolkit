# AgentMail Toolkit — Node / TypeScript

[![npm](https://img.shields.io/npm/v/agentmail-toolkit)](https://www.npmjs.com/package/agentmail-toolkit)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

Pre-built email tools for TypeScript/JavaScript agent frameworks. Give your AI agent its own email inbox in minutes.

## Installation

```bash
npm install agentmail-toolkit
```

## Setup

Get your API key from [AgentMail](https://agentmail.to) (free tier available).

```bash
export AGENTMAIL_API_KEY=your-api-key
```

## Vercel AI SDK

```typescript
import { openai } from '@ai-sdk/openai'
import { AgentMailToolkit } from 'agentmail-toolkit/ai-sdk'
import { generateText } from 'ai'

const toolkit = new AgentMailToolkit()

const { text } = await generateText({
    model: openai('gpt-4o'),
    system: 'You are an email agent that can create inboxes, send, and receive emails.',
    tools: toolkit.getTools(),
    prompt: 'Create an inbox and send a test email to hello@example.com',
    maxSteps: 10,
})
```

## LangChain

```typescript
import { AgentMailToolkit } from 'agentmail-toolkit/langchain'

const tools = new AgentMailToolkit().getTools()
// Use with LangGraph createReactAgent or any LangChain agent
```

## MCP Server

Use the built-in MCP server with Claude Desktop, Cursor, Windsurf, or any MCP client:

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

## Custom API Key

```typescript
const toolkit = new AgentMailToolkit({ apiKey: 'your-api-key' })
```

## Available Tools

`list_inboxes` · `create_inbox` · `get_inbox` · `delete_inbox` · `list_threads` · `get_thread` · `send_message` · `reply_to_message` · `forward_message` · `update_message` · `get_attachment` · `create_draft` · `list_drafts` · `get_draft` · `update_draft` · `send_draft` · `delete_draft`

## Links

- [AgentMail Docs](https://docs.agentmail.to)
- [TypeScript SDK (`agentmail`)](https://github.com/agentmail-to/agentmail-node)
- [Examples](https://github.com/agentmail-to/agentmail-examples)
