```markdown
# Ferris

**High-performance self-hosted AI agent runtime written in Rust**  
Inspired by OpenClaw + Hermes Agent.

Ferris is a single-binary, memory-safe AI agent that can use tools, keep memory, and improve over time.

---

## What is this?

Ferris combines the best ideas from:

- **OpenClaw** → multi-channel gateway + tool system + sessions
- **Hermes Agent** → learning loop + persistent memory + self-improving skills

All rebuilt from scratch in Rust for maximum performance, safety, and minimal resource usage.

---

## Current Status

**Phase 1 – Core Agent Runtime** (in progress)

- [x] Project structure
- [ ] Tool trait system
- [ ] Basic LLM client (OpenAI-compatible)
- [ ] ReAct-style agent loop
- [ ] Simple CLI
- [ ] Conversation memory

Later phases will add:
- Concurrent workers
- Messaging channels (Telegram, Discord…)
- Skill system + learning loop
- Sandboxing
- Multi-agent support

---

## Architecture (Minimal)

```
User → CLI / Gateway
         ↓
    Agent Runtime
         ↓
   ┌─────┴─────┐
   │           │
 Tools       LLM
   │           │
 Memory ←─────┘
```

Core components:
- **Agent Loop** – Think → Act → Observe
- **Tool System** – Everything the agent can do is a `Tool`
- **Memory** – Conversation + long-term facts
- **LLM Client** – Talks to any OpenAI-compatible provider

---

## Quick Start

```bash
# Clone
git clone https://github.com/yourname/ferris
cd ferris

# Build
cargo build --release

# Run
./target/release/ferris
```

Set your API key:
```bash
export OPENAI_API_KEY=sk-...
# or any OpenAI-compatible endpoint
```

---

## Project Structure

```
src/
├── main.rs              # Entry point
├── agent/               # Core agent loop
├── tools/               # Tool trait + implementations
├── llm/                 # LLM providers
├── memory/              # Conversation + persistent memory
└── gateway/             # Future: messaging channels
```

---

## Design Goals

| Goal                    | How we achieve it                  |
|-------------------------|------------------------------------|
| Single binary           | Pure Rust, no runtime              |
| Low resource usage      | Zero-cost abstractions + async     |
| Memory safety           | Ownership + borrow checker         |
| Extensible tools        | Trait-based system                 |
| Self-improving          | Skill generation (later phases)    |

---

## Roadmap

1. **Phase 1** – Working agent + tools + CLI
2. **Phase 2** – Concurrent execution + job queue
3. **Phase 3** – First messaging channel
4. **Phase 4** – Persistent memory + learning loop
5. **Phase 5** – Multi-agent + sandboxing

---

## Contributing

This is an open learning + production-oriented project.  
PRs that keep the code simple and idiomatic Rust are welcome.

---

## License

MIT
```

---

Would you like me to also generate the actual first `Cargo.toml` + folder structure + empty modules so you can start coding right away?