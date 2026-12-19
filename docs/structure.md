# Project structure

```
dianasms-esms/
├── AGENTS.md                 Main agent instructions
├── CLAUDE.md                 Links to AGENTS.md
├── README.md                 What it is, install and use, history
├── LICENSE                   MIT
├── composer.json             Package name, PHP/Laravel constraints, PSR-4 autoload
├── .gitignore                vendor, composer.lock
├── config/
│   └── esms.php              ESMS_* settings from .env
├── src/
│   └── Esms.php              The sender class
├── skills/
│   └── task-log-manage/
│       └── SKILL.md          How to manage tasks and logs
└── docs/
    ├── analysis.md           What the package does and findings
    ├── architecture.md       How a send flows
    ├── structure.md          This file
    ├── plans/                Plans (empty)
    ├── tasks/                Tasks (empty)
    └── logs/
        ├── index.md          Log index (do not read unless needed)
        └── 2026-12-19-analysis-docs-fixes.md
```
