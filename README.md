# Agent Knowledge Engine

Reusable engineering guidance and local knowledge tools for AI coding agents. This repository contains approved skills and documentation, an MCP server for searching that knowledge, and utilities for connecting a project to the shared checkout.

The engine supplies guidance and retrieval tools. It does not create or run your application, and its setup commands do not prove that a coding-agent host has loaded the MCP server.

## What is included

- **Engineering knowledge:** reusable Markdown guidance and [approved Agent Skills](09-shared-knowledge/skill-index.md).
- **Knowledge MCP server:** exposes `search_knowledge`, `brain_search`, and `brain_status`. MCP write tools are disabled by default.
- **Local knowledge brain:** indexes approved knowledge locally and supports lexical, graph, and optional Ollama-backed semantic retrieval.
- **Project setup:** creates project-level agent instructions and MCP configuration for GitHub Copilot, Codex, Claude Code, or a combination of them.
- **Additional tools:** [Knowledge Updater](knowledge-updater/README.md), [Universal Installer](universal-installer/README.md), [Project Bootstrap](project-bootstrap/README.md), [Intelligence Engine](intelligence-engine/README.md), and [Universal Skills Engine](skill-engine/README.md). Each tool's README describes its scope and limitations.

## Requirements

- Git
- Node.js 22 or newer
- npm 9 or newer
- Ollama is optional. Install it separately only if you want Ollama-backed brain features.

## Quick start

The engine is cloned once. Each project is created in a separate folder beside the engine and connects to that checkout.

In PowerShell, choose a parent folder you can write to and clone the repository:

```powershell
$repoParent = Join-Path $env:USERPROFILE "source"
New-Item -ItemType Directory -Path $repoParent -Force | Out-Null
Set-Location $repoParent
git clone https://github.com/EJprogrammer1231/agent-knowledge-engine.git
Set-Location .\agent-knowledge-engine
npm ci
```

Run the interactive project setup from the engine folder:

```powershell
npm run project:start
```

Enter a project name and choose GitHub Copilot, Codex, Claude Code, or all three. The installer creates the project folder beside the engine and writes the selected project-level setup files. It does not copy the engine or install application dependencies. When setup finishes, run the `Set-Location` command printed by the installer to enter the new project; a child process cannot change the current PowerShell directory.

Run `npm ci` once per engine checkout. To create another project, return to the engine folder and run `npm run project:start` again with a different project name. If PowerShell blocks `npm.ps1`, use `npm.cmd ci` and `npm.cmd run project:start` instead.

## Set up the optional Ollama brain

The brain works without Ollama using lexical and graph retrieval. Ollama adds local embeddings and model-assisted task analysis and summaries. The integration uses Ollama's loopback API at `http://127.0.0.1:11434` by default.

### 1. Install and start Ollama

Install Ollama using its [official download page](https://ollama.com/download), then start it using the installed app or service for your operating system. The engine does not install or start Ollama, change its network settings, or download models for you.

### 2. Download the models used by the included MCP brain

In a terminal, download the embedding model and language model:

```powershell
ollama pull nomic-embed-text:latest
ollama pull qwen3:4b
```

These commands download model files through Ollama. [`nomic-embed-text:latest`](https://ollama.com/library/nomic-embed-text) creates embeddings; [`qwen3:4b`](https://ollama.com/library/qwen3) is used for task analysis and bounded context summaries. Model speed and memory use depend on your computer.

### 3. Build the local index

From the engine folder, check the runtime and build the index:

```powershell
npm run ollama -- doctor
npm run brain -- index --embedding-model nomic-embed-text:latest --ollama-model qwen3:4b
npm run brain -- status
```

The index, graph, and embeddings are stored under `.ai-skills-brain/`, which is ignored by Git. The index includes Markdown from the approved knowledge and Agent Skills directories. You can search it from the engine folder:

```powershell
npm run brain -- search "secure API authentication"
```

If Ollama or a model is unavailable, the brain reports the issue and falls back to lexical retrieval where possible. It does not pull missing models automatically. See [Ollama setup details](OLLAMA-SETUP-GUIDE.md) and the [brain architecture](LOCAL-ENGINEERING-BRAIN-ARCHITECTURE.md) for more.

## Connect an agent to the knowledge MCP server

`npm run project:start` writes configuration that points to the current engine checkout and instructions that reference its shared knowledge. It does not install the skills into the host's native Skills directory. Open the generated project in your coding-agent host, approve or trust the project if prompted, then check the host's MCP tool list for `search_knowledge`, `brain_search`, and `brain_status`.

The installer checks the configuration it writes. It cannot verify that Copilot, Codex, or Claude Code loaded the server. Keep the engine checkout at its configured path; if you move it or switch checkouts, rerun project setup and review the generated local paths before sharing project configuration.

## Development

Run these commands from the engine folder:

```powershell
npm test
npm run check
```

See [contribution guidance](CONTRIBUTING.md) before changing reusable knowledge.

## Security and privacy

The generated MCP configuration disables knowledge write tools by default. Review generated project files and local paths before sharing them. The Ollama adapter uses a loopback endpoint by default and rejects non-loopback plain HTTP endpoints; the brain may send task text and retrieved knowledge to the local Ollama runtime for its configured model operations. Do not expose Ollama's API to the internet.

Do not add secrets, private project rules, customer information, or personal data to reusable guidance.

## License

MIT. See [LICENSE](LICENSE), [provenance](docs/PROVENANCE.md), and [contribution guidance](CONTRIBUTING.md).
