# Pattern 02 — Handoff / multi-agent

## Intent
Split work across **specialist agents** (research → summarize → reply).

## When to use
- One prompt is too overloaded  
- Different tools/permissions per role  
- You want clearer evals per step  

## Structure
```text
Router/Orchestrator → Research Agent → Summarizer Agent → User-facing Agent
```

## Design tips
- Define a clear contract between agents (inputs/outputs)  
- Prefer fewer agents with sharp roles  
- Trace handoffs as first-class spans  

## Failure modes
- Ping-pong between agents  
- Context loss at handoff boundaries  
- Duplicate tool calls  

## Interview one-liner
“Multi-agent is useful when specialization beats one mega-prompt — not as a default architecture.”
