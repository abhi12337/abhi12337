## Hi, I'm Abheesht Tripathi 👋

**I build AI agents and the backends behind them, and make them safe to ship.**
I test AI agents for prompt injection and tool misuse, and build Postgres / Supabase backends that hold up.
AI Security & Backend Engineer · Go · Python · Node.js · Postgres · Docker · Kubernetes · AWS · Azure

🎓 M.Tech, NIT Kurukshetra · B.Tech, NSUT West Campus

---

### 🔬 Research

| Study | Result |
|---|---|
| **[MCP server safety directory](https://aireviewready.in/mcp/servers/)**: popular open-source MCP servers graded A–F on safety hygiene (tool safety labels, pinned installs, risky config); every published grade checked against the code, with the file and line | Only **5 of 191** pin the version in their install instructions. [Full report](https://aireviewready.in/mcp/report/2026-12/) · [check your own MCP config](https://aireviewready.in/tools/mcp-config-checker/) · [request a re-check](https://github.com/abhi12337/mcp-safety-board) |
| **25 popular open-source Supabase projects** (about 240K GitHub stars combined), every finding reviewed against the code | **3 of 22** real apps had a policy that let other people read or change users' data. Being reported privately to the maintainers, not named |

Security findings in other people's code go to the maintainers privately first. I only publish totals.

### 🎮 Try it

- **[Spot the AI attack](https://aireviewready.in/checks/spot-the-ai-attack/)**: a 2-minute game with 10 real AI agent attacks (poisoned MCP tools, invisible rules-file text, zero-click image leaks). Tap the line that hijacks the AI.
- **[Free checks in your browser](https://aireviewready.in/checks/)**: the checkers below, running locally in the page. Nothing is uploaded.

---

### 🛡️ Open-source security tools

**[reviewready](https://github.com/abhi12337/reviewready)**: one command that runs all of the checks below on an AI app repo and grades it A–F, with the file, line and fix for every finding. GitHub Action included.

```bash
uvx --from git+https://github.com/abhi12337/reviewready reviewready scan .
```

The individual checkers: each prints the exact fix and fails CI. Standard library only, MIT.

| Tool | Catches |
|---|---|
| [mcp-audit](https://github.com/abhi12337/mcp-audit) | MCP servers and configs: tool input reaching a shell, files, SQL, URLs or eval; leaked tokens; unpinned packages |
| [rules-file-audit](https://github.com/abhi12337/rules-file-audit) | Hidden instructions and invisible Unicode in `.cursorrules`, `CLAUDE.md`, `AGENTS.md`; auto-approve settings |
| [inject-test](https://github.com/abhi12337/inject-test) | Runs 57 prompt-injection attacks against your own LLM app in CI and reports which ones worked |
| [supa-launch-check](https://github.com/abhi12337/supa-launch-check) | Supabase: missing RLS, `using (true)` policies, leaked service_role keys, public buckets |
| [firebase-launch-check](https://github.com/abhi12337/firebase-launch-check) | Firebase: open rules, test mode left on, sign-in-only checks, service account keys |
| [key-leak-check](https://github.com/abhi12337/key-leak-check) | OpenAI / Anthropic / Stripe keys shipped to the browser via `NEXT_PUBLIC_`, `VITE_` and bundles |
| [route-auth-check](https://github.com/abhi12337/route-auth-check) | API routes with no auth, IDOR, open Server Actions, admin routes without role checks |
| [webhook-check](https://github.com/abhi12337/webhook-check) | Stripe, Razorpay, GitHub, Shopify webhooks that skip or break signature verification |
| [llm-cost-lint](https://github.com/abhi12337/llm-cost-lint) | LLM calls with no output cap or timeout, unbounded history, uncached prompts, retired models |
| [pg-launch-check](https://github.com/abhi12337/pg-launch-check) | Postgres: unindexed foreign keys, locking migrations, N+1, per-request pools, SQL injection |

📝 Writing: [Prompt injection meets your MCP server: 8 patterns to check](https://dev.to/abheesht_builds/prompt-injection-meets-your-mcp-server-8-patterns-to-check-and-a-tool-that-finds-them-593g)

---

### 💼 Work with me

I build AI agents and apps, and review and fix the ones you have: agent tool permissions, Supabase and Firebase access rules, Postgres performance, webhooks and queues. Fixed scope, fixed price, written results. More at [aireviewready.in](https://aireviewready.in/).

📫 abheeshttripathi890@gmail.com · 𝕏 [@AbheeshtTr10795](https://x.com/AbheeshtTr10795)
