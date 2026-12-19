# VYNTRIX-Debugging-Agent

[![VYNTRIX Ecosystem](https://img.shields.io/badge/VYNTRIX-Autonomous%20Agent-22D3EE)](https://github.com/Gowthamkumar09/VYNTRIX)
[![CI](https://github.com/Gowthamkumar09/VYNTRIX-Debugging-Agent/actions/workflows/ci.yml/badge.svg)](https://github.com/Gowthamkumar09/VYNTRIX-Debugging-Agent/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

> **Developed and maintained by VYNTRIX AI.**  
> Part of the [VYNTRIX Autonomous Engineering Ecosystem](https://github.com/Gowthamkumar09/VYNTRIX).

## Overview

Runs JavaScript/ESM syntax verification, parses error stack traces, and guards patch verification.

## Capabilities

- Executes node --check over target scripts to isolate syntax defects
- Parses V8 stack trace file paths and line numbers deterministically

## Architecture

```text
VYNTRIX-Debugging-Agent/
├── src/
│   ├── agent.mjs          # Core autonomous agent implementation
│   └── cli.mjs            # CLI execution runner
├── test/
│   └── agent.test.mjs     # Automated verification suite (node:test)
├── .github/workflows/ci.yml
├── .env.example
└── package.json
```

## Installation

```bash
git clone https://github.com/Gowthamkumar09/VYNTRIX-Debugging-Agent.git
cd VYNTRIX-Debugging-Agent
cp .env.example .env
npm test
```

## Usage Example

```javascript
import { runAgent } from './src/agent.mjs';
console.log(await runAgent({ file: './src/agent.mjs' }));
```

CLI execution:

```bash
node src/cli.mjs '{}'
```

## Technologies

- Node.js 24
- node:child_process
- node:test

## License

MIT License — Developed and maintained by VYNTRIX AI.
