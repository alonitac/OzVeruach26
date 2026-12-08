# Model Context Protocol (MCP)

We want our agent to talk with some API. 

There are many use cases for this. For exmaple - In the [CI tutorial](github_actions_intro.md), when a CI workflows fails, you copied the log from GitHub and pasted it to your agent, instead, we want our agent to talk to GitHub API directly and get the logs.

## MCP: an API for agents

A regular API is made for developers: a person reads the docs once and writes the exact request using `curl`, Python code, or any other client.
If we want our agent to do so, it has to figure it all out every time: search the docs, formulate a `curl` request, dig through a huge JSON response.

**MCP** (Model Context Protocol) is an open standard for an **API for agents**. The owner of a system (GitHub, AWS, or you) writes an **MCP server** that offers a short menu of **tools**. Each tool says in plain words what it does and what arguments it needs.

You connect a server once, and every agent can use it: Claude Code, VS Code Copilot, Cursor, and your own LangGraph agent.

## The protocol

TODO: draw a figure 

- **Host:** the AI app that runs the LLM loop (Claude Code, your LangGraph agent).
- **Client:** a connection inside the host, one per server.
- **Server:** a program that offers tools. It knows nothing about the LLM.

The LLM doesn't know MCP exists. It sees tool descriptions in its request, like your any other hand-written tools.

When your agent want to talk to a server, it opens a **session**. The server sends back a **session id**, and the agent uses it in every request. The session ends when the agent closes it, or when the server times out.

Every session goes like this:

```mermaid
sequenceDiagram
    participant C as Client
    participant S as MCP server
    C->>S: initialize
    S-->>C: server info + session id
    C->>S: tools/list
    S-->>C: [{name, description, inputSchema}, ...]
    C->>S: tools/call {name, arguments}
    S-->>C: {content, isError}
```

Two **transports** carry these messages:

- **stdio:** the host starts the server as a child process, and they talk over stdin/stdout. For local tools.

TODO - simple figure - mcp client and server on your local machine

- **Streamable HTTP:** the server is a web server, and every message is a `POST /mcp`. For remote servers and services.

TODO simple figure server is remote client is in local machine 

## Claude Code as an MCP client

Let's configure Claude Code to talk with an MCP server. Servers are listed in a file named `.mcp.json`, in the root of your repo. After you change it, restart the Claude Code session. Then:

- `/mcp` shows every server, whether it is connected, and its tools.
- Before every MCP tool call, Claude Code shows the arguments and asks you to allow it.

### GitHub: read the CI logs

> [!NOTE]
> This uses the GitHub CLI (`gh`). If you don't have it, [install it](https://cli.github.com), then run `gh auth login` and follow the steps.

Create `.mcp.json` in the root of your repo:

```json
{
  "mcpServers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/",
      "headersHelper": "echo \"{\\\"Authorization\\\": \\\"Bearer $(gh auth token)\\\"}\"",
      "headers": {
        "X-MCP-Toolsets": "context,actions,pull_requests"
      }
    }
  }
}
```

- `headersHelper`: a command that Claude Code runs on every connection, and uses its output as extra headers. Here it asks `gh` for its token, so the token itself is never written in the file.
- `X-MCP-Toolsets`: load only 3 of GitHub's many tool groups, to keep the context small.

Restart the Claude Code session. It asks you to approve the new server, choose yes.

**Test it.** Run `/mcp` and check that `github` is connected. Then ask:

> List the last 3 pull requests in my repo



### AWS: ask about your resources

Let's add an MCP server for AWS:

```json
"aws": {
  "type": "stdio",
  "command": "uvx",
  "args": [
    "mcp-proxy-for-aws@1.6.2",
    "https://aws-mcp.us-east-1.api.aws/mcp",
    "--metadata", "AWS_REGION=us-east-1"
  ]
}
```

Ask:

> Is my registry EC2 instance running? Does its security group allow port 8000?

