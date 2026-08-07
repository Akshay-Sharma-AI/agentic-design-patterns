<p align="center">
  <a href="https://akkshaysharma.com/"><img src="https://img.shields.io/badge/Website-akkshaysharma.com-0F2C59?style=for-the-badge" alt="Website"></a>
  <a href="https://www.linkedin.com/in/aakshaysharma/"><img src="https://img.shields.io/badge/LinkedIn-Akkshay%20Sharma-0A66C2?style=for-the-badge&logo=linkedin" alt="LinkedIn"></a>
  <a href="https://github.com/Akshay-Sharma-AI/agentic-ai-12-week-roadmap"><img src="https://img.shields.io/badge/Course-12%20Week%20Roadmap-2E8B57?style=for-the-badge" alt="Course"></a>
</p>

<h1 align="center">Agentic Design Patterns</h1>

<p align="center">
  <b>A practical playbook of agent patterns used in real GenAI systems</b><br>
  Handoffs · tools · memory · guardrails · RAG · graphs · MCP — explained for builders & PMs
</p>

---

## Who this is for

- Students in the [12-week Agentic AI roadmap](https://github.com/Akshay-Sharma-AI/agentic-ai-12-week-roadmap)  
- Engineers moving from chatbots → agents  
- PMs who need interview-ready language for agent architectures  

**Author:** [Akkshay Sharma](https://akkshaysharma.com/)

---

## Pattern index

| # | Pattern | One-line | Doc |
|---|---------|----------|-----|
| 1 | Tool-using agent | LLM chooses tools to complete a goal | [`patterns/01-tool-use.md`](./patterns/01-tool-use.md) |
| 2 | Handoff / multi-agent | Specialist agents pass work downstream | [`patterns/02-handoff.md`](./patterns/02-handoff.md) |
| 3 | RAG-augmented agent | Retrieve before reason/generate | [`patterns/03-rag-agent.md`](./patterns/03-rag-agent.md) |
| 4 | Guardrailed agent | Policy checks on input/output/tools | [`patterns/04-guardrails.md`](./patterns/04-guardrails.md) |
| 5 | Memory & persistence | Short-term vs long-term state | [`patterns/05-memory.md`](./patterns/05-memory.md) |
| 6 | Graph / loop agent | Nodes, edges, retries, branches | [`patterns/06-graph-loops.md`](./patterns/06-graph-loops.md) |
| 7 | MCP-connected agent | Standard tool/context protocol | [`patterns/07-mcp.md`](./patterns/07-mcp.md) |

---

## Mental model

```text
Goal → Plan → Act (tools/RAG) → Observe → (Loop or Handoff) → Respond
                 ↑________________guardrails + tracing________________↑
```

**n8n note:** A visual n8n workflow is often the same idea as a LangGraph-style graph — nodes, edges, branches — without requiring Python fluency first.

---

## How to use

1. Read one pattern per day  
2. Map it to a product you know (support, research, ops)  
3. Sketch the flow on paper (or in n8n)  
4. Name the pattern in interviews  

---

## Related repos

- [agentic-ai-12-week-roadmap](https://github.com/Akshay-Sharma-AI/agentic-ai-12-week-roadmap)  
- [rag-lab-handbook](https://github.com/Akshay-Sharma-AI/rag-lab-handbook)  
- [Simple-llm-apps](https://github.com/Akshay-Sharma-AI/Simple-llm-apps)  
- [ai-pm-interview-kit](https://github.com/Akshay-Sharma-AI/ai-pm-interview-kit)  

---

## Mentorship

<p align="center">
  <a href="https://akkshaysharma.com/"><img src="https://img.shields.io/badge/Mentorship-akkshaysharma.com-2E8B57?style=for-the-badge" alt="Mentorship"></a>
  <a href="https://www.linkedin.com/in/aakshaysharma/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin" alt="LinkedIn"></a>
</p>

## License

MIT — see [`LICENSE`](./LICENSE).
