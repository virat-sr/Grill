# Interview Question Bank — SDE3 Fullstack

Scenario-based interview questions graded by difficulty. Each question tests a specific concept via a realistic industry scenario, includes expected answer signals, and lists follow-up topics to drill deeper.

## Structure

```
├── frontend/
│   ├── javascript/          # JS/TS core language (90 questions)
│   │   ├── easy.md          # 15 — closures, hoisting, coercion, spread, typeof
│   │   ├── medium.md        # 15 — promises, async/await, Proxy, generators, TS generics
│   │   └── hard.md          # 15 — event loop internals, V8 deopt, memory leaks, tree-shaking
│   └── react/               # React ecosystem (90 questions)
│       ├── easy.md          # 15 — hooks, state, keys, controlled inputs, error boundaries
│       ├── medium.md        # 15 — perf, context, code splitting, optimistic UI, auth flow
│       └── hard.md          # 15 — Fiber, SSR streaming, CRDTs, micro-frontends, a11y
├── backend/
│   ├── python/              # Python core language (90 questions)
│   │   ├── easy.md          # 15 — mutable defaults, GIL, decorators, context managers
│   │   ├── medium.md        # 15 — asyncio, metaclasses, descriptors, multiprocessing
│   │   └── hard.md          # 15 — CPython bytecode, memory profiling, C3 MRO, pickle RCE
│   └── fastapi/             # FastAPI + AI backend (90 questions)
│       ├── easy.md          # 15 — routing, Pydantic, Depends, CORS, async vs sync handlers
│       ├── medium.md        # 15 — SQLAlchemy async, JWT auth, WebSocket, SSE, testing
│       └── hard.md          # 15 — LLM streaming, multi-tenant RLS, model routing, prompt injection
└── README.md
```

**Total: 180 scenario-based questions** (45 easy + 45 medium + 45 hard)

## Question Format

Each question includes:
- **Concept** — what's being tested
- **Scenario** — realistic industry situation
- **Ask** — the actual interview question
- **Expected signals** — what a good answer includes
- **Follow-up** — deeper concepts to explore

## Scoring

| Score | Meaning |
|-------|---------|
| 0 | No meaningful answer |
| 1 | Identifies the problem, shallow fix |
| 2 | Solid solution with trade-offs |
| 3 | Production-grade, edge cases, observability |

**SDE3 bar:** Easy 13/15, Medium 10/15, Hard 8/15 — no zeros.

## References

- [sudheerj/javascript-interview-questions](https://github.com/sudheerj/javascript-interview-questions) (518 questions)
- [sudheerj/reactjs-interview-questions](https://github.com/sudheerj/reactjs-interview-questions) (356 questions)
- [touheedk/fastapi-interview-questions-and-answers-2026](https://github.com/touheedk/fastapi-interview-questions-and-answers-2026) (344 questions)
- [habeebputhiyakath/Python interview gist](https://gist.github.com/habeebputhiyakath/affa5ff6813e2b06e8d1b25a50121246)
