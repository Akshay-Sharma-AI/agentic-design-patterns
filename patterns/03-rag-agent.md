# Pattern 03 — RAG-augmented agent

## Intent
Ground answers in **retrieved documents** before generation.

## Pipeline
```text
Ingest → Chunk → Embed → Store → Retrieve → (Rerank) → Generate
```

## When to use
- Private knowledge bases  
- Fresh/enterprise content  
- “Chat with your docs” products  

## Design tips
- Chunking quality > model size for many RAG failures  
- Cite sources in the UX when possible  
- Evaluate groundedness, not just fluency  

## See also
[rag-lab-handbook](https://github.com/Akshay-Sharma-AI/rag-lab-handbook)

## Interview one-liner
“RAG is a product decision: retrieve the right context cheaply before asking the model to speak.”
