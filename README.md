# Hey, I'm Andre

I build narrow, zero-dependency Python tools for the AI agent ecosystem.

Every tool solves one problem. Every tool has tests. No bloat.

---

## The Toolkit

### Agent Infrastructure

| Tool | What it does | Tests |
|------|-------------|-------|
| **[agent-circuit](https://github.com/crithstudio-hash/agent-circuit)** | Circuit breaker for tool calls. When tools fail, your agent degrades gracefully instead of looping. | 59 |
| **[agent-guard](https://github.com/crithstudio-hash/agent-guard)** | Block prompt injection, path traversal, and SQL injection at the tool-call boundary. Sub-millisecond. | 76 |
| **[agent-bill](https://github.com/crithstudio-hash/agent-bill)** | See exactly what your agent run costs. One function. Bundled pricing for 45+ models. | 42 |
| **[singleflight-agents](https://github.com/crithstudio-hash/singleflight-agents)** | Collapses duplicate in-flight tool calls across parallel agents into one execution. | 5 |

### AI/LLM Developer Tools

| Tool | What it does | Tests |
|------|-------------|-------|
| **[ghostlines](https://github.com/crithstudio-hash/ghostlines)** | Finds code your team merged but never understood. Comprehension debt scanner for git repos. | 102 |
| **[crowdllm](https://github.com/crithstudio-hash/crowdllm)** | Ask multiple AI models, they vote, you get a better answer. 3 cheap models beat 1 expensive one. | 213 |
| **[vcr-llm](https://github.com/crithstudio-hash/vcr-llm)** | Record and replay LLM API conversations for deterministic testing. 14 providers supported. | 109 |

---

**783 tests** across 7 tools. Zero required dependencies. Python 3.10+. MIT licensed.

All tools install with one command:
```bash
pip install ghostlines agent-circuit agent-guard agent-bill crowdllm vcr-llm singleflight-agents
```

---

### What I'm working on

Building tools that make AI agents safer, cheaper, and more observable. If your agent loops, leaks, overspends, or ships code nobody understands -- there's a tool here for that.

Currently exploring: instruction decay measurement, LLM behavioral drift detection, and context budget optimization.
