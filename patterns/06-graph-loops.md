# Pattern 06 — Graph / loop agents (LangGraph mental model)

## Intent
Model agents as a **graph**: nodes (steps), edges (flow), with **loops and branches**.

## Why it matters
Linear chains break when agents need to retry, branch on tool results, or escalate.

## Mapping to no-code
Your **n8n workflow** is often the visual version of the same idea.

## Concepts
- **Node** — LLM call, tool call, human step  
- **Edge** — next step  
- **Branch** — conditional path  
- **Loop** — retry until quality gate passes or max attempts  

## Interview one-liner
“LangGraph is where serious agent control flow is heading; I recognize the names and can map them to workflows I’ve built.”

## Name recognition (not construction)
LangGraph (primary) · LangChain · CrewAI · AutoGen
