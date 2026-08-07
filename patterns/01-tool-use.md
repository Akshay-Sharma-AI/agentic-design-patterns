# Pattern 01 — Tool-using agent

## Intent
Let the model **call tools** (search, APIs, calculators, tickets) instead of guessing.

## When to use
- The task needs live or private data  
- The task needs an action (create, update, notify)  
- Hallucinated facts would be costly  

## Structure
```text
User → Agent (LLM) → Tool call → Tool result → Agent → User
```

## Design tips
- Keep tool schemas strict (JSON args)  
- Limit tools per agent (avoid “god agents”)  
- Log every tool call for tracing  

## Failure modes
- Infinite tool loops  
- Wrong tool selection  
- Missing auth/permissions  

## Interview one-liner
“A tool-using agent is an LLM with a controlled action space and observability.”
