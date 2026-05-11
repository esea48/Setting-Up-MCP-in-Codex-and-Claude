## Setup
- MCP Server: `https://docs.langchain.com/mcp`
- Query tested: "Using the langchain-docs MCP, how do I create a simple LangChain chain?"

## Claude Code
- Added via: `claude mcp add langchain-docs --transport http https://docs.langchain.com/mcp`
- Status: Connected
- Result: Returned docs on create_agent (modern), LCEL pipe (|) style, and legacy LLMChain

## Codex (VS Code)
- Added via Codex Settings → MCP Servers → Add Server
- Config: `[mcp_servers.langchain-docs] enabled = true, url = "https://docs.langchain.com/mcp"`
- Status: Connected
- Result: Returned LCEL pipe example using ChatPromptTemplate + init_chat_model

## Conclusion
Both assistants successfully queried the LangChain documentation MCP server.
EOF