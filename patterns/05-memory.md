# Pattern 05 — Memory & persistence

## Intent
Give agents continuity across turns and sessions.

## Types
| Memory | Lifetime | Example |
|--------|----------|---------|
| Working / short-term | Current session | Chat history |
| Long-term | Across sessions | User prefs, past tickets |
| Episodic | Event log | “Last deploy failed for reason X” |
| Vector memory | Semantic recall | Similar past cases |

## Design tips
- Don’t dump full history into every prompt (cost + noise)  
- Separate **memory write** policy from **memory read**  
- Respect retention/privacy rules  

## Interview one-liner
“Memory is a data product: what you store, why, for how long, and who can retrieve it.”
