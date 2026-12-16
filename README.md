# joint-agent-audit-phase-gate

An agent skill that enforces a joint audit between a Main Agent and a Second-Opinion Agent at every phase boundary. It keeps work scoped, regression-free, fast, lean, and readable, and it requires a written Phase Gate Report before any next phase starts.

The skill body lives in [SKILL.md](SKILL.md) and is the single source of truth. This README only explains it.

## What it enforces

- **Strict scope discipline:** only the assigned goal and checklist item get touched.
- **Zero regressions:** existing functionality is preserved and verified, not assumed.
- **Speed and performance first:** no change ships if it makes the app slower.
- **Anti-bloat minimalism:** no redundant abstractions, dead branches, or low-value lines.
- **Human maintainability:** code a developer can read and debug without friction.
- **A mandatory joint audit** with a second-opinion agent before every phase transition, ending in a Phase Gate Report backed by real evidence: builds, tests, timings, diff size.

## When it activates

- Before starting a new phase or checklist item.
- When a task or phase is complete and needs sign-off.
- When asked for a joint audit, phase gate, or second-opinion review.
- When reviewing scope, regressions, performance, dead code, readability, or commit hygiene.

## Install

Copy the skill folder into your agent's skills directory.

Global install for OpenCode (macOS/Linux):

```bash
git clone https://github.com/IceCool30/joint-agent-audit-phase-gate.git \
  ~/.config/opencode/skills/joint-agent-audit-phase-gate
```

Global install for OpenCode (Windows PowerShell):

```powershell
git clone https://github.com/IceCool30/joint-agent-audit-phase-gate.git "$HOME\.config\opencode\skills\joint-agent-audit-phase-gate"
```

Project-level install: place the folder at `.opencode/skills/joint-agent-audit-phase-gate/` inside the repository.

## License

MIT — see [LICENSE](LICENSE).
