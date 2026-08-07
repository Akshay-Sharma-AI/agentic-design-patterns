# Pattern 07 — MCP-connected agent

## Intent
Use **Model Context Protocol (MCP)** so models/tools/apps connect in a standard way.

## Why product teams care
- Less custom glue per integration  
- Clearer security boundaries for tools  
- Portable agent capabilities across hosts  

## Mental model
```text
Host (IDE/app) ↔ MCP client ↔ MCP servers (tools/resources) ↔ Agent/LLM
```

## Design tips
- Treat MCP servers like APIs: auth, scopes, audit logs  
- Document which tools are available in the README of your demo  
- Start with one high-value server, not ten  

## Interview one-liner
“MCP standardizes how agents get tools and context — I can explain it and ship a demo that uses the concept.”
