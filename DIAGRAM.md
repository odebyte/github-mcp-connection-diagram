# 📊 Detailed MCP–GitHub Connection Diagrams

This file contains extended, standalone diagrams for the GitHub MCP connection architecture.

---

## 1. Full Data Flow (Detailed)

```mermaid
flowchart TD
    User(["👤 User (odebyte)"])

    subgraph TextCortex ["🧠 TextCortex Platform"]
        Chat["ZenoChat / AI Agent (Project Manager role)"]
        ToolRegistry["Tool Registry (lists available MCP tools)"]
        ContextWindow["Context Window (stores tool results + history)"]
    end

    subgraph MCP ["⚙️ Model Context Protocol Layer"]
        MCPServer["MCP Server (github_171d16)"]
        Toolsets["Enabled Toolsets: context, issues, pull_requests, repos, users"]
        AuthHandler["Auth Handler (OAuth Token / PAT)"]
    end

    subgraph GitHub ["🐙 GitHub Platform"]
        GHAPI["GitHub REST API v3"]
        R1["📁 Repos"]
        R2["🐛 Issues"]
        R3["🔀 Pull Requests"]
        R4["👤 Users & Teams"]
        R5["🔍 Code Search"]
        R6["📝 Commits & Branches"]
    end

    User -->|"Natural language request"| Chat
    Chat -->|"Determines intent"| ToolRegistry
    ToolRegistry -->|"Selects appropriate tool"| MCPServer
    MCPServer --> Toolsets
    MCPServer --> AuthHandler
    AuthHandler -->|"Bearer token injection"| GHAPI
    GHAPI --- R1
    GHAPI --- R2
    GHAPI --- R3
    GHAPI --- R4
    GHAPI --- R5
    GHAPI --- R6
    GHAPI -->|"JSON response"| MCPServer
    MCPServer -->|"Parsed tool result"| ContextWindow
    ContextWindow -->|"Informs response"| Chat
    Chat -->|"Human-readable answer"| User
```

---

## 2. Tool Call Lifecycle

```mermaid
stateDiagram-v2
    [*] --> UserInput : User sends message
    UserInput --> IntentAnalysis : AI reads prompt
    IntentAnalysis --> ToolSelection : Needs GitHub data?
    IntentAnalysis --> DirectResponse : No tool needed
    ToolSelection --> ToolCall : Tool selected
    ToolCall --> APIRequest : MCP sends request
    APIRequest --> APISuccess : 200 OK
    APIRequest --> APIError : 4xx or 5xx
    APISuccess --> ResultInjection : Data added to context
    APIError --> ErrorHandling : Retry or Report error
    ResultInjection --> ResponseGeneration : AI formulates answer
    ErrorHandling --> ResponseGeneration : AI explains the issue
    DirectResponse --> ResponseGeneration
    ResponseGeneration --> [*] : Response delivered to user
```

---

## 3. Authentication and Token Safety

```mermaid
flowchart LR
    Token["🔑 GitHub PAT or OAuth Token (stored in TextCortex connector settings)"]
    MCPLayer["⚙️ MCP Auth Handler (never exposes token to AI model)"]
    AIModel["🤖 AI Model (only sees structured JSON results)"]
    GitHubAPI["🐙 GitHub API (validates token server-side)"]

    Token -- "Securely stored" --> MCPLayer
    AIModel -- "Tool call request (no token)" --> MCPLayer
    MCPLayer -- "HTTP request with Authorization header" --> GitHubAPI
    GitHubAPI -- "Response data (JSON)" --> MCPLayer
    MCPLayer -- "Structured result only" --> AIModel
```

---

## 4. Supported Operations Reference

| Category | Operation | GitHub API Endpoint |
|---|---|---|
| Repos | List user repos | GET /search/repositories |
| Repos | Get file contents | GET /repos/{owner}/{repo}/contents/{path} |
| Repos | Create or update file | PUT /repos/{owner}/{repo}/contents/{path} |
| Repos | List branches | GET /repos/{owner}/{repo}/branches |
| Repos | List commits | GET /repos/{owner}/{repo}/commits |
| Issues | List issues | GET /repos/{owner}/{repo}/issues |
| Issues | Create issue | POST /repos/{owner}/{repo}/issues |
| Issues | Add comment | POST /repos/{owner}/{repo}/issues/{n}/comments |
| Pull Requests | List PRs | GET /repos/{owner}/{repo}/pulls |
| Pull Requests | Create PR | POST /repos/{owner}/{repo}/pulls |
| Pull Requests | Merge PR | PUT /repos/{owner}/{repo}/pulls/{n}/merge |
| Pull Requests | Submit review | POST /repos/{owner}/{repo}/pulls/{n}/reviews |
| Users | Get current user | GET /user |
| Users | Search users | GET /search/users |
| Search | Search code | GET /search/code |

---

*Part of the [github-mcp-connection-diagram](https://github.com/odebyte/github-mcp-connection-diagram) repository.*
