# Pattern 04 — Guardrailed agent

## Intent
Enforce **policy and safety** around inputs, outputs, and tool actions.

## Layers
1. **Input** — prompt injection / PII checks  
2. **Planning** — disallow dangerous tools  
3. **Output** — moderation, schema validation  
4. **Action** — human approval for irreversible steps  

## When to use
Always for customer-facing or action-taking agents.

## Design tips
- Pair guardrails with **tracing** (know what failed)  
- Fail closed for high-risk actions  
- Measure false positive rate (UX vs safety)  

## Interview one-liner
“Guardrails are product requirements — not an afterthought bolted on at launch.”
