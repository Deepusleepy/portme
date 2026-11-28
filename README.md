# Portme

A Claude Code skill that ports a feature, codebase, or API into a new codebase and verifies that the new version behaves the same.

```text
You:    port the login flow from ../old-express-app into this Next.js app

Portme: Scope: session login, logout, and "remember me".
        Out of scope: OAuth providers and password reset. Confirm?
        Mode: Standard (login is costly if it is wrong).
        Plan: write down what "same login" means, build the checks,
        port in reviewed pieces, compare with the old app, and stop
        for your OK before switching over. Model plan: your choice.
        Proceed?
```

Portme works from source code or from a running app you can only observe from the outside.

## Install

```bash
mkdir -p ~/.claude/skills
git clone --branch v0.1.0 --depth 1 \
  https://github.com/Deepusleepy/portme.git ~/.claude/skills/portme
```

This pins the install to the reviewed `v0.1.0` tag. For a project-local install, clone into `.claude/skills/portme` inside your repo. Restart Claude Code if it is already running.

## Use it

Ask Claude Code to port something:

- "port the shortcuts system from `<repo>` into my app"
- "migrate this service to Go"
- "make my editor behave like X's"

Portme restates the scope, picks a mode, and asks you to confirm once. It also tells you when a port workflow is overkill or when writing the feature fresh makes more sense.

## Modes

| Mode | Use it for | Your checkpoints |
|---|---|---|
| **Quick** | One local behavior that is cheap to verify | Approve the plan, then accept the result. |
| **Standard** | A feature with real behavior risk | Phases 0 to 6, with a stop for you at each phase. |
| **Large-scale** | Many similar units across multiple workers | Same phases, plus queues, two reviewers per unit, and a model plan you approve first. |

## Good to know

- Large ports include a model plan stating which model writes code and which reviews it. You approve the plan before work starts.
- Portme stores its contract, status, and check fixtures in `.port/`. Commit it to keep a resumable trail, or gitignore it. Inspect fixtures before committing because captures from a running app can contain private data.
- Portme may ask to add permission denies in `.claude/settings.json` so expensive checks do not run by accident. You approve that edit. Denies are a guardrail, not a security boundary. See [Trust and limits](docs/trust.md).
- Do not use Portme for network ports or firewalls, `git clone`, database schema migrations (Alembic, Flyway, Rails), plain data copies, behavior-preserving deploys, or routine refactors.

## Docs and files

- [SKILL.md](SKILL.md) defines the modes, phases 0 to 6, and standing rules.
- [Validation ledger](VALIDATION.md) records what has actually been run.
- [Glossary](docs/glossary.md), [Trust and limits](docs/trust.md), [Recorded examples](docs/examples.md), and [Comparison with Anthropic's migration kit](docs/anthropic-kit.md).
- [references/](references/) holds detailed guides for sizing, quick mode, contracts, judging, mapping, stress testing, loops, verification, cutover, observed-only sources, and execution trust.
- [templates/](templates/), [prompts/](prompts/), and [scripts/](scripts/) (`port_queue.py`, `depmap.py`, `manifest_from_depmap.py`, `referee_runner.py`, and tests in `scripts/tests/`).

## Provenance

The workflow builds on Anthropic's article ["How Anthropic runs large-scale code migrations with Claude Code"](https://claude.com/blog/ai-code-migration) and its companion repo [code-migration-kit-with-claude-code](https://github.com/anthropics/code-migration-kit-with-claude-code) (Apache-2.0). Portme is an independent generalization written for feature ports, framework and API moves, config systems, and observed-only apps. It ships its own queue runner and dependency mapper and does not include the kit's C/C++ mapper or build daemon. See [docs/anthropic-kit.md](docs/anthropic-kit.md) for a full comparison.

## License

MIT. See [LICENSE](LICENSE).
