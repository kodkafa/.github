```text
██╗  ███╗ ██████╗ ███████╗ ██╗  ███╗ ██████╗ ███████╗ ██████╗
██║ ███╔╝██╔═══██╗██╔═══██╗██║ ███╔╝██╔═══██╗██╔════╝██╔═══██╗
█████╔═╝ ██║   ██║██║   ██║█████╔═╝ ████████║█████╗  ████████║
██╔═███╗ ██║   ██║██║   ██║██╔═███╗ ██╔═══██║██╔══╝  ██╔═══██║
██║  ███╗╚██████╔╝███████╔╝██║  ███╗██║   ██║██║     ██║   ██║
╚═╝  ╚══╝ ╚═════╝ ╚══════╝ ╚═╝  ╚══╝╚═╝   ╚═╝╚═╝     ╚═╝   ╚═╝
```
[![Open Source](https://img.shields.io/badge/Open%20Source-Contributions%20welcome-blue)](https://github.com/kodkafa/.github/blob/main/CONTRIBUTING.md)


**KODKAFA** is a non-commercial, independent open-source initiative focused on developer tooling. 
We are not a startup or a hosted service; we publish and maintain open-source projects and welcome contributions.

---

## Featured Projects

### > KOD — Persistent CLI for your scripts (with memory)
[![License](https://img.shields.io/github/license/kodkafa/kod)](https://github.com/kodkafa/kod/blob/main/LICENSE)
[![Latest Release](https://img.shields.io/github/v/release/kodkafa/kod?display_name=tag)](https://github.com/kodkafa/kod/releases)
[![Last Commit](https://img.shields.io/github/last-commit/kodkafa/kod)](https://github.com/kodkafa/kod/commits/main)

A persistent meta-runner for local scripts and micro-tools. Runs plugins via TUI/CLI, remembers per-plugin args and execution context.  
→ Repo: https://github.com/kodkafa/kod

**Install (macOS / Homebrew):**
```sh
brew tap kodkafa/tap
brew install --cask kodkafa
```

### > Terminol — Terminal-first UX for React (plugin-driven)
[![License](https://img.shields.io/github/license/kodkafa/terminol)](https://github.com/kodkafa/terminol/blob/main/LICENSE)
[![Last Commit](https://img.shields.io/github/last-commit/kodkafa/terminol)](https://github.com/kodkafa/terminol/commits/main)

A browser-based, plugin-driven terminal component for React apps. Built with shadcn/ui + Tailwind, designed as a reusable command surface.
 - Repo: https://github.com/kodkafa/terminol
 - Demo: https://kodkafa.com

**Install (shadcn registry):**
```bash
npx shadcn@latest add https://www.kodkafa.com/registry/terminol.json
```

### > KODKAFA UI — Extended shadcn/ui library + docs
[![License](https://img.shields.io/github/license/kodkafa/ui)](https://github.com/kodkafa/ui/blob/main/LICENSE)
[![Last Commit](https://img.shields.io/github/last-commit/kodkafa/ui)](https://github.com/kodkafa/ui/commits/main)

A fork/extension of shadcn/ui for building a custom component library and registry-driven distribution.

 - Repo: https://github.com/kodkafa/ui
 - Docs: https://ui.kodkafa.com/docs

### > Coffee Engine — Modular payment verification for AI tools
[![License](https://img.shields.io/github/license/kodkafa/coffeeengine)](https://github.com/kodkafa/coffeeengine/blob/main/LICENSE)
[![Last Commit](https://img.shields.io/github/last-commit/kodkafa/coffeeengine)](https://github.com/kodkafa/coffeeengine/commits/main)

A step-based, modular payment verification system to gate premium features for Custom GPTs & AI APIs.

 - Repo: https://github.com/kodkafa/coffeeengine
 - Demo: https://coffeeengine.vercel.app

### > Homebrew Tap
[![Last Commit](https://img.shields.io/github/last-commit/kodkafa/tap)](https://github.com/kodkafa/tap/commits/main)

Homebrew tap for KODKAFA distribution.
 - Repo: https://github.com/kodkafa/tap

## KODKAFA CLI Plugins

KOD plugins are installable packages (git URL or local folder) that KOD can manage and run as tools.

### nataly — natal chart calculations & report generator (Python)
[![License](https://img.shields.io/github/license/kodkafa/nataly)](https://github.com/kodkafa/nataly/blob/main/LICENSE)
[![Last Commit](https://img.shields.io/github/last-commit/kodkafa/nataly)](https://github.com/kodkafa/nataly/commits/main)

 - Repo: https://github.com/kodkafa/nataly
 - Library: https://pypi.org/project/nataly

**Install:**
```bash
kod add https://github.com/kodkafa/nataly.git
kod load nataly
```

More plugins will be listed here as they are published.

## Contributing 

We welcome contributions—ideas, bug reports, documentation improvements, and PRs.

- Start with Issues (bug/feature discussion)
- Keep PRs focused and small when possible
- Follow each repository’s conventions (lint/test/build)
- For UI-specific rules, see: https://github.com/kodkafa/ui/blob/main/CONTRIBUTING.md

If you’re unsure where to start, open an issue describing your use-case and constraints.
[CONTRIBUTING.md](https://github.com/kodkafa/.github/blob/main/CONTRIBUTING.md)

## Contact

- Website: https://kodkafa.com
- LinkedIn: https://linkedin.com/kodkafa
- Lead Maintainer: goker - https://goker.me
- GitHub: https://github.com/gokerDEV