# AgentMail Toolkit — Python

[![PyPI](https://img.shields.io/pypi/v/agentmail-toolkit)](https://pypi.org/project/agentmail-toolkit/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

Pre-built email tools for Python agent frameworks. Give your AI agent its own email inbox in minutes.

## Installation

```bash
pip install agentmail-toolkit
```

## Setup

Get your API key from [AgentMail](https://agentmail.to) (free tier available).

```bash
export AGENTMAIL_API_KEY=your-api-key
```

## OpenAI Agents SDK

```python
from agentmail_toolkit.openai import AgentMailToolkit
from agents import Agent, Runner

agent = Agent(
    name="Email Agent",
    instructions="You are an agent that can send, receive, and manage emails.",
    tools=AgentMailToolkit().get_tools(),
)

result = Runner.run_sync(agent, "Create a new inbox and send a welcome email to team@example.com")
print(result.final_output)
```

## LangChain

```python
from agentmail_toolkit.langchain import AgentMailToolkit
from langchain_openai import ChatOpenAI
from langgraph.prebuilt import create_react_agent

tools = AgentMailToolkit().get_tools()
agent = create_react_agent(ChatOpenAI(model="gpt-4o"), tools)

result = agent.invoke({"messages": [("user", "Check my inbox for new emails")]})
```

## LiveKit Agents

```python
from agentmail_toolkit.livekit import AgentMailToolkit

toolkit = AgentMailToolkit()
tools = toolkit.get_tools()
# Use with your LiveKit voice agent
```

## Custom API Key

```python
toolkit = AgentMailToolkit(api_key="your-api-key")
```

## Available Tools

`list_inboxes` · `create_inbox` · `get_inbox` · `delete_inbox` · `list_threads` · `get_thread` · `send_message` · `reply_to_message` · `forward_message` · `update_message` · `get_attachment` · `create_draft` · `list_drafts` · `get_draft` · `update_draft` · `send_draft` · `delete_draft`

## Links

- [AgentMail Docs](https://docs.agentmail.to)
- [Python SDK (`agentmail`)](https://github.com/agentmail-to/agentmail-python)
- [Examples](https://github.com/agentmail-to/agentmail-examples)
