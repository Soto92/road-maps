# AI Agents

## Overview

An AI agent is a system that uses a model to reason, plan, and take actions toward a goal. Unlike a single prompt-response call, an agent can call tools, observe results, revise its plan, and continue until the task is complete or a stopping condition is met.

## AI Agents

### Use Cases

- Research and information gathering.
- Customer support with account actions.
- Coding assistants that edit and run code.
- Workflow automation across multiple systems.
- Data analysis and report generation.
- Personal assistants that manage calendars and tasks.

### ReAct Prompting

ReAct interleaves **reasoning** and **acting**:

1. Think about the next step.
2. Choose a tool and input.
3. Observe the result.
4. Repeat until the goal is reached.

This pattern makes agent behavior more transparent and easier to debug than a single opaque call.

### Tools and Function Calling

Tools are the agent's interface to the world: search, databases, APIs, code execution, file systems, and calendars. Function calling lets the model request a structured tool invocation with validated arguments.

Key concerns:

- **Schemas:** clear names, descriptions, and parameter types.
- **Permissions:** least privilege and explicit user consent.
- **Validation:** reject malformed or unsafe inputs.
- **Timeouts and retries:** tools fail; the agent must recover.
- **Observability:** log every tool call and result.

### Multi-Agent Systems

Multiple agents can collaborate through patterns such as:

- **Orchestrator–worker:** a planner delegates subtasks.
- **Supervisor:** a coordinator monitors and routes work.
- **Debate:** agents critique each other to improve answers.
- **Swarm/handoff:** agents pass control based on specialization.

**Tradeoffs:** multi-agent systems can improve specialization and parallelism, but add coordination cost, latency, context sharing problems, and debugging difficulty. Start with a single agent unless there is a clear need.

## Building Agents

- **Manual implementation:** build the loop, tool registry, and state handling yourself. Maximum control.
- **Claude Agent SDK:** Anthropic's toolkit for building agents with tools and context.
- **Vertex AI Agent Builder:** Google Cloud's agent development platform.
- **OpenAI AgentKit and Agent SDK:** OpenAI's tools for agent workflows and orchestration.
- **Google ADK:** Agent Development Kit for building and deploying agents.

## Model Context Protocol (MCP)

MCP standardizes how applications provide tools, resources, and prompts to models.

### Core Components

- **MCP Host:** the application that runs the model and manages connections.
- **MCP Client:** the component that connects to servers and exposes capabilities.
- **MCP Server:** provides tools, resources, and prompts.
- **Data Layer:** the protocol messages and schemas.
- **Transport Layer:** how messages move (e.g., stdio or HTTP).
- **Skills:** reusable capabilities exposed to the model.
- **Apps:** applications that embed MCP capabilities.

### Development

- Build an MCP server that exposes tools and resources.
- Build a client that discovers and invokes them.
- Connect to local servers (stdio) and remote servers (HTTP).
- Validate inputs, enforce permissions, and log calls.

## Tradeoffs

| Choice | Benefit | Cost |
| --- | --- | --- |
| Single agent | Simpler, cheaper, easier to debug | Limited specialization |
| Multi-agent | Specialization and parallelism | Coordination and latency |
| More tools | Greater capability | More failure modes and risk |
| Autonomous loops | Handles complex tasks | Unpredictable cost and behavior |
| Human-in-the-loop | Safety and control | Slower and less automated |

## Best Practices

- Define clear goals, constraints, and stopping conditions.
- Give the agent the smallest set of tools it needs.
- Validate tool inputs and outputs; never trust the model blindly.
- Add timeouts, retries, and budget limits.
- Log reasoning, tool calls, and observations.
- Require human approval for destructive or high-impact actions.
- Evaluate agents on end-to-end tasks, not just individual responses.
- Sandbox code execution and file access.

## Common Pitfalls

- Infinite loops and runaway token costs.
- Prompt injection through tool outputs or retrieved content.
- Overly broad permissions.
- Poor error messages that confuse the agent.
- Assuming the agent will ask for help when stuck.

## Related Topics

- [Context Engineering](03-ContextEngineering.md)
- [RAGs](06-RAGs.md)
- [AI Safety and Ethics](08-AISafetyAndEthics.md)
