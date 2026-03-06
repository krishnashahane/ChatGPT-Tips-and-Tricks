# ChatGPT-Tips-and-Tricks
<p align="center">
  <img src="https://img.shields.io/badge/Tips-25_Pro_Tricks-blueviolet?style=for-the-badge&logo=openai&logoColor=white" alt="25 Pro Tips"/>
  <img src="https://img.shields.io/badge/Words-10K+-orange?style=for-the-badge" alt="10K+ Words"/>
  <img src="https://img.shields.io/badge/Level-Beginner_to_Expert-green?style=for-the-badge" alt="All Levels"/>
  <img src="https://img.shields.io/badge/Updated-March_2026-blue?style=for-the-badge" alt="Updated"/>
</p>

<h1 align="center">🖥️ ChatGPT CLI — The Ultimate Power User's Bible</h1>

<h3 align="center"><em>25 Pro Tips & Tricks That Will Make You Mass-Quit Your Browser Tabs Forever</em></h3>

<p align="center">
  <strong>The most comprehensive guide to using ChatGPT from your terminal.</strong><br>
  From zero to mass-automating your entire workflow in one README.
</p>

<p align="center">
  <a href="#-quick-start">Quick Start</a> •
  <a href="#-the-25-pro-tips">The Tips</a> •
  <a href="#-tool-comparison-matrix">Comparison</a> •
  <a href="#-contributing">Contributing</a>
</p>

---

> **"The terminal is where productivity goes to thrive."** — Every developer who stopped context-switching to a browser tab.

If you're still alt-tabbing to ChatGPT's web interface every time you need AI help, you're burning hundreds of micro-interruptions per day. Each one costs you context, momentum, and flow state. This guide will show you how to permanently move your AI workflow into the terminal — where it belongs.

This isn't a surface-level overview. This is 25 battle-tested techniques covering **five different ChatGPT CLI tools**, from one-line installs to building fully autonomous agent pipelines. Whether you're a student just getting started, a sysadmin managing fleets of servers, or a developer shipping production code — there's something here that will permanently change how you work.

---

## 📖 Table of Contents

- [Why Use ChatGPT From the Terminal?](#-why-use-chatgpt-from-the-terminal)
- [Quick Start](#-quick-start)
- [Tool Comparison Matrix](#-tool-comparison-matrix)
- [The 25 Pro Tips](#-the-25-pro-tips)
  - [Tip 1: Choose the Right CLI Tool for Your Use Case](#tip-1-choose-the-right-cli-tool-for-your-use-case)
  - [Tip 2: Master Pipe-Based Workflows](#tip-2-master-pipe-based-workflows)
  - [Tip 3: Generate Shell Commands With Natural Language](#tip-3-generate-shell-commands-with-natural-language)
  - [Tip 4: Use Chat Sessions for Iterative Problem-Solving](#tip-4-use-chat-sessions-for-iterative-problem-solving)
  - [Tip 5: Auto-Generate Git Commit Messages](#tip-5-auto-generate-git-commit-messages)
  - [Tip 6: Analyze Logs Instantly](#tip-6-analyze-logs-instantly)
  - [Tip 7: Build a Shell Integration Hotkey](#tip-7-build-a-shell-integration-hotkey)
  - [Tip 8: Use Prompt Files for Reusable Contexts](#tip-8-use-prompt-files-for-reusable-contexts)
  - [Tip 9: Create Multi-Provider Configurations](#tip-9-create-multi-provider-configurations)
  - [Tip 10: Leverage Thread-Based Context Management](#tip-10-leverage-thread-based-context-management)
  - [Tip 11: Use Code Mode for Clean Output](#tip-11-use-code-mode-for-clean-output)
  - [Tip 12: Automate Batch File Processing](#tip-12-automate-batch-file-processing)
  - [Tip 13: Run an Agent Mode for Multi-Step Automation](#tip-13-run-an-agent-mode-for-multi-step-automation)
  - [Tip 14: Integrate MCP Servers for External Tool Access](#tip-14-integrate-mcp-servers-for-external-tool-access)
  - [Tip 15: Use Image and Audio I/O From the Terminal](#tip-15-use-image-and-audio-io-from-the-terminal)
  - [Tip 16: Build Custom Functions for Repeated Tasks](#tip-16-build-custom-functions-for-repeated-tasks)
  - [Tip 17: Manage API Costs With Token Tracking](#tip-17-manage-api-costs-with-token-tracking)
  - [Tip 18: Chain Multiple CLI Tools Together](#tip-18-chain-multiple-cli-tools-together)
  - [Tip 19: Use REPL Mode for Interactive Debugging](#tip-19-use-repl-mode-for-interactive-debugging)
  - [Tip 20: Set Up Codex CLI for Agentic Coding](#tip-20-set-up-codex-cli-for-agentic-coding)
  - [Tip 21: Create Bash Aliases and Wrapper Functions](#tip-21-create-bash-aliases-and-wrapper-functions)
  - [Tip 22: Secure Your API Keys Properly](#tip-22-secure-your-api-keys-properly)
  - [Tip 23: Use Local Models as a Fallback](#tip-23-use-local-models-as-a-fallback)
  - [Tip 24: Build a Personal Knowledge Pipeline](#tip-24-build-a-personal-knowledge-pipeline)
  - [Tip 25: Create a Complete Developer Automation Toolkit](#tip-25-create-a-complete-developer-automation-toolkit)
- [Cheat Sheet](#-cheat-sheet)
- [Troubleshooting](#-troubleshooting)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🤔 Why Use ChatGPT From the Terminal?

Before diving into the tips, let's establish why this matters. Here are the concrete advantages:

**Zero context-switching.** You're already in the terminal writing code, running servers, managing infrastructure. Adding AI assistance without leaving this environment keeps you in flow state. Research in cognitive psychology consistently shows that task-switching has a significant cost — sometimes taking over 20 minutes to fully re-engage with deep work after an interruption.

**Pipe-native workflows.** The Unix philosophy of composable tools applies perfectly to AI. When ChatGPT is a CLI tool, you can pipe logs into it, redirect its output into files, chain it with `grep`, `awk`, `sed`, and every other tool in your arsenal. This is impossible with a web interface.

**Automation at scale.** You can embed ChatGPT calls inside bash scripts, cron jobs, CI/CD pipelines, and Makefiles. Need to generate documentation for 50 files? Write a loop. Need to analyze error logs every morning? Schedule it. The browser can't do this.

**Cost efficiency.** API-based CLI tools typically cost a fraction of a ChatGPT Plus subscription for average usage. You pay per token, meaning simple queries cost fractions of a cent. Power users who send hundreds of queries per day will still spend less than a monthly subscription in most cases.

**Reproducibility.** Every CLI interaction can be logged, scripted, and version-controlled. Your prompts become code. Your workflows become shareable. Your automation becomes infrastructure.

---

## 🚀 Quick Start

Choose your path based on what you need. You can be up and running in under 2 minutes:

### Path A: ShellGPT (Best for general terminal productivity)

```bash
pip install shell-gpt
export OPENAI_API_KEY="sk-your-key-here"
sgpt "What is the fastest way to find large files on Linux?"
```

### Path B: kardolus/chatgpt-cli (Best for multi-provider power users)

```bash
brew install kardolus/tap/chatgpt     # macOS
# or: go install github.com/kardolus/chatgpt-cli@latest
export OPENAI_API_KEY="sk-your-key-here"
chatgpt "Explain Kubernetes pods in simple terms"
```

### Path C: OpenAI Codex CLI (Best for agentic coding)

```bash
npm install -g @openai/codex
codex    # Authenticate with ChatGPT account
```

### Path D: chatGPT-shell-cli (Best for minimal setup — just bash + curl)

```bash
curl -sS https://raw.githubusercontent.com/0xacx/chatGPT-shell-cli/main/install.sh | sudo -E bash
export OPENAI_KEY="sk-your-key-here"
chatgpt
```

### Path E: gpt-cli (Best for multi-model power users — GPT + Claude)

```bash
pip install gpt-command-line
gpt general    # Start a general assistant session
```

---

## 📊 Tool Comparison Matrix

| Feature | ShellGPT (`sgpt`) | kardolus CLI | Codex CLI | Shell CLI | gpt-cli |
|---|---|---|---|---|---|
| **Language** | Python | Go | Rust | Bash | Python |
| **Install** | `pip install` | `brew` / `go install` | `npm install` | `curl` script | `pip install` |
| **Shell command gen** | ✅ `--shell` | ❌ | ✅ (agent) | ✅ `command:` | ❌ |
| **Code generation** | ✅ `--code` | ✅ | ✅ | ✅ | ✅ |
| **Piping support** | ✅ | ✅ | ✅ | ✅ | ❌ |
| **Chat sessions** | ✅ `--chat` | ✅ threads | ✅ sessions | ✅ `--chat-context` | ✅ |
| **Image input** | ✅ | ✅ `--image` | ✅ | ✅ iTerm | ❌ |
| **Image generation** | ❌ | ✅ `--draw` | ❌ | ✅ `image:` | ❌ |
| **Audio support** | ❌ | ✅ `--audio` | ❌ | ❌ | ❌ |
| **Agent mode** | ✅ functions | ✅ `--agent` | ✅ native | ❌ | ❌ |
| **MCP support** | ❌ | ✅ | ✅ | ❌ | ❌ |
| **Local models** | ✅ Ollama | ✅ LLaMA | ✅ `--oss` | ❌ | ✅ Claude |
| **Multi-provider** | ✅ OpenRouter | ✅ Azure/Perplexity | ❌ OpenAI only | ❌ OpenAI only | ✅ |
| **Shell integration** | ✅ Ctrl+L | ❌ | ❌ | ❌ | ❌ |
| **Cost tracking** | ❌ | ❌ | ❌ | ✅ per session | ✅ |

---

## 💡 The 25 Pro Tips

### Tip 1: Choose the Right CLI Tool for Your Use Case

The biggest mistake newcomers make is picking the wrong tool. There's no single "best" ChatGPT CLI — it depends entirely on what you're building.

**Use ShellGPT (`sgpt`) if:**
- You want the fastest path from "I need a command" to "it's running"
- You're a sysadmin or DevOps engineer who lives in the terminal
- You want Ctrl+L shell integration that feels native
- You need function calling for custom automation

**Use kardolus/chatgpt-cli if:**
- You work with multiple LLM providers (OpenAI, Azure, Perplexity, LLaMA)
- You need image/audio I/O from the terminal
- You want agent mode with safety controls and budget limits
- You need MCP tool integration

**Use OpenAI Codex CLI if:**
- You're primarily doing software development
- You want an AI agent that can read, edit, and run code in your repo
- You need multi-agent collaboration for complex tasks
- You want session resumption for long-running work

**Use chatGPT-shell-cli if:**
- You want zero dependencies (just bash and curl)
- You're on a restricted system where you can't install Python/Node
- You want the absolute simplest setup possible
- You just need basic Q&A and image generation

**Use gpt-cli if:**
- You want to switch between GPT and Claude in the same tool
- You prefer configurable assistant personas
- You need extended thinking mode for complex reasoning

The key insight: **install multiple tools.** There's no rule saying you can only have one. Most power users have ShellGPT for quick commands, Codex CLI for coding sessions, and kardolus CLI for everything else.

---

### Tip 2: Master Pipe-Based Workflows

This is the single most powerful technique in the entire guide. Unix pipes transform ChatGPT from a chatbot into a composable data processor.

**Basic pattern: Feed data into ChatGPT**

```bash
# Explain a file
cat complex_script.sh | sgpt "Explain this script in simple terms"

# Summarize a document
cat meeting_notes.md | sgpt "Summarize the key decisions and action items"

# Translate content
cat english.txt | sgpt "Translate this to Spanish" > spanish.txt
```

**Intermediate pattern: Chain with Unix tools**

```bash
# Find errors in logs, then explain them
grep "ERROR" /var/log/app.log | tail -20 | sgpt "Explain these errors and suggest fixes"

# Analyze git changes
git diff HEAD~5 | sgpt "Summarize the changes made in these commits"

# Process JSON data
curl -s https://api.example.com/data | jq '.results[]' | sgpt "Analyze this data for trends"
```

**Advanced pattern: Output redirection and chaining**

```bash
# Generate code and save to file
sgpt --code "Write a Python script to monitor CPU usage every 5 seconds" > monitor.py

# Generate a command, then execute it
sgpt --shell "find all files larger than 100MB in /home" --execute

# Chain: generate Dockerfile, review it, then build
sgpt --code "Write a Dockerfile for a Node.js app with PM2" | tee Dockerfile | sgpt "Review this Dockerfile for security issues"
```

**Pro pattern: Dynamic context injection**

```bash
# Include directory structure as context
sgpt "Suggest improvements to this project structure: $(find . -type f -name '*.py' | head -30)"

# Include environment info
sgpt "Debug this issue on my system: $(uname -a), Python: $(python3 --version), Error: $(cat error.log | tail -5)"

# Include multiple files
cat src/main.py src/utils.py | sgpt "Find potential bugs in this codebase"
```

The key principle: **anything that produces text output can become ChatGPT input.** Logs, configs, code, API responses, system information — pipe it all.

---

### Tip 3: Generate Shell Commands With Natural Language

Stop Googling for command syntax. ShellGPT's `--shell` flag (or `-s`) is purpose-built for this, and it's context-aware — it knows your OS and shell.

```bash
# Basic command generation
sgpt -s "compress all PNG files in current directory to a tar.gz archive"
# -> tar -czf images.tar.gz *.png

# Complex multi-step commands
sgpt -s "find all Python files modified in the last 24 hours, count their total lines"
# -> find . -name "*.py" -mtime -1 -exec wc -l {} + | tail -1

# Docker operations
sgpt -s "start nginx with docker, forward ports 80 and 443, mount current folder as webroot"
# -> docker run -d -p 443:443 -p 80:80 -v $(pwd):/usr/share/nginx/html nginx

# System administration
sgpt -s "list all users who logged in today with their login times"
# -> last -s today

# Network operations
sgpt -s "check which process is using port 3000"
# -> lsof -i :3000
```

**Auto-execute with confirmation:**

```bash
sgpt -s "update my system" --execute
# On Ubuntu: sudo apt update && sudo apt upgrade -y
# On macOS: sudo softwareupdate -i -a
# -> Execute shell command? [y/N]: y
```

The tool detects your OS and shell automatically. The same prompt produces different commands on macOS vs Ubuntu vs Arch Linux. This is incredibly powerful for cross-platform work — you describe *what* you want, and it gives you the *how* for your specific environment.

**Pro tip:** Combine with the `--chat` flag to iteratively refine commands:

```bash
sgpt --chat refine -s "set up a cron job to backup my database every night at 2am"
# -> 0 2 * * * pg_dump mydb > /backups/mydb_$(date +\%Y\%m\%d).sql
sgpt --chat refine -s "also compress the backup and delete files older than 7 days"
# -> 0 2 * * * pg_dump mydb | gzip > /backups/mydb_$(date +\%Y\%m\%d).sql.gz && find /backups -name "*.sql.gz" -mtime +7 -delete
```

---

### Tip 4: Use Chat Sessions for Iterative Problem-Solving

One-shot queries are useful, but real problem-solving is iterative. Chat sessions preserve context across multiple exchanges, letting you drill into problems progressively.

**ShellGPT sessions:**

```bash
# Start a named session
sgpt --chat debug_session "I'm getting a segfault in my C program when processing large files"
# -> Could you share the relevant code and the exact error message?

sgpt --chat debug_session "Here's the function: $(cat process.c)"
# -> The issue appears to be in your buffer allocation...

sgpt --chat debug_session "I applied your fix, now I'm getting a different error: $(./myprogram 2>&1)"
# -> This new error suggests a file descriptor leak...
```

**kardolus/chatgpt-cli threads:**

```bash
# Each thread maintains its own isolated context
chatgpt --thread backend-api "I'm designing a REST API for a task management app"
chatgpt --thread backend-api "Add authentication using JWT"
chatgpt --thread backend-api "Now add rate limiting"

# Switch to a different thread without losing the API context
chatgpt --thread frontend-ui "I need a React component for displaying tasks"
```

**Codex CLI session resumption:**

```bash
# Start a coding session
codex "Refactor the auth module to use OAuth2"

# Later, resume where you left off
codex resume --last
# or pick from recent sessions
codex resume
```

The mental model: think of sessions as **conversation branches in your terminal.** Each one maintains its own context, so you can work on multiple problems simultaneously without cross-contamination.

**When to use sessions vs one-shots:**
- **One-shot:** Simple factual questions, unit conversions, quick command lookups
- **Session:** Debugging, architecture discussions, code reviews, multi-step implementations

---

### Tip 5: Auto-Generate Git Commit Messages

This is one of the highest-ROI tricks in the entire guide. Writing good commit messages takes time and mental energy. Let AI analyze your diff and generate a meaningful message automatically.

**Basic approach:**

```bash
# Generate a commit message from staged changes
git diff --staged | sgpt "Generate a concise git commit message for these changes"

# One-liner: stage, generate, commit
git add . && git commit -m "$(git diff --cached | sgpt 'Write a conventional commit message, one line only')"
```

**Add it as a git alias:**

```bash
# Add to your .gitconfig
git config --global alias.ai-commit '!f() { git commit -m "$(git diff --cached | sgpt \"Write a conventional commit message. Format: type(scope): description. One line only, max 72 chars.\")"; }; f'

# Now just use:
git add .
git ai-commit
```

**More sophisticated version with commit body:**

```bash
git config --global alias.ai-commit-full '!f() { \
  DIFF=$(git diff --cached); \
  MSG=$(echo "$DIFF" | sgpt "Generate a git commit message with: 1) A subject line using conventional commits format (type(scope): description, max 72 chars) 2) A blank line 3) A bullet-point body explaining the key changes. Be specific, not generic."); \
  git commit -m "$MSG"; \
}; f'
```

**With kardolus CLI:**

```bash
git diff --staged | chatgpt "Generate a conventional commit message for this diff. Subject line only, max 72 characters."
```

This technique alone saves 5-10 minutes per day for active developers. Over a year, that's 30-60 hours of reclaimed time — and your commit history becomes dramatically more readable.

---

### Tip 6: Analyze Logs Instantly

Log analysis is one of the most natural use cases for piped AI. Instead of manually parsing through walls of text, feed your logs directly to ChatGPT.

**Docker container logs:**

```bash
docker logs --tail 50 my_app | sgpt "Analyze these logs. Find errors, warnings, and anomalies. Suggest fixes."
```

**System logs:**

```bash
journalctl -u nginx --since "1 hour ago" | sgpt "Summarize what happened with nginx in the last hour. Flag any issues."
```

**Application error logs:**

```bash
tail -100 /var/log/app/error.log | sgpt "Categorize these errors by type, frequency, and severity. Which should I fix first?"
```

**CI/CD build failures:**

```bash
# Pipe your failed build output
cat build_output.log | sgpt "This CI build failed. Identify the root cause and suggest how to fix it."
```

**Security log analysis:**

```bash
grep "Failed password" /var/log/auth.log | tail -50 | sgpt "Analyze these failed SSH login attempts. Are any IPs suspicious? Should I block any?"
```

**Multi-source correlation:**

```bash
{
  echo "=== NGINX ERRORS ==="
  tail -20 /var/log/nginx/error.log
  echo "=== APP ERRORS ==="
  tail -20 /var/log/app/error.log
  echo "=== SYSTEM LOAD ==="
  uptime
} | sgpt "Correlate these logs and system metrics. Is there a connection between the errors and system load?"
```

**Pro tip:** Create a log analysis alias:

```bash
alias analyze-logs='function _al() { tail -${2:-50} "$1" | sgpt "Analyze these logs: find errors, patterns, and suggest fixes"; }; _al'

# Usage:
analyze-logs /var/log/syslog 100
```

---

### Tip 7: Build a Shell Integration Hotkey

ShellGPT has a killer feature that most people overlook: **native shell integration** that puts AI suggestions directly into your terminal input line.

**Setup:**

```bash
sgpt --install-integration
# Restart your terminal
```

After installation, pressing `Ctrl+L` (default keybinding) activates ShellGPT. Here's what happens:

1. You type a natural language description in your terminal
2. Press `Ctrl+L`
3. ShellGPT replaces your input with the actual shell command
4. You review it, edit if needed, and press Enter to execute

**Example workflow:**

```
$ find all python files larger than 1MB modified this week
# Press Ctrl+L
$ find . -name "*.py" -size +1M -mtime -7
# Review, press Enter to execute
```

This integration works in both Bash and Zsh. It's the closest thing to having an AI co-pilot embedded directly in your shell, and it's dramatically faster than typing `sgpt -s "..."` every time.

**Customizing the keybinding:**

The integration adds a few lines to your `.bashrc` or `.zshrc`. You can modify the keybinding by editing these lines. For example, to use `Ctrl+G` instead:

```bash
# In your .bashrc or .zshrc, find the sgpt integration lines
# and change the keybinding:
bind '"\C-g": " \C-b\C-k \C-u`sgpt --shell <<< \"\C-y\"`\e\C-e\er\C-a\C-y\C-h\C-e\e \C-y\ey\C-x\C-x\C-d"'
```

---

### Tip 8: Use Prompt Files for Reusable Contexts

Instead of typing long system prompts every time, save them to files and reference them. This turns your prompt engineering into version-controllable infrastructure.

**With kardolus/chatgpt-cli:**

```bash
# Create a prompt file
cat > ~/.chatgpt-cli/prompts/code-reviewer.txt << 'EOF'
You are a senior software engineer performing a code review. 
Focus on: security vulnerabilities, performance issues, code smells, 
and adherence to SOLID principles. Be specific and cite line numbers.
Rate severity as: CRITICAL, WARNING, or SUGGESTION.
EOF

# Use it
chatgpt --prompt ~/.chatgpt-cli/prompts/code-reviewer.txt < my_code.py
```

**With chatGPT-shell-cli:**

```bash
# Create an init prompt file
cat > ~/.chatgpt_prompts/devops.txt << 'EOF'
You are a senior DevOps engineer specializing in Kubernetes, 
Terraform, and AWS. Give concise, production-ready answers. 
Always consider security, scalability, and cost implications.
Include relevant CLI commands in your responses.
EOF

# Use it with the init prompt flag
chatgpt --init-prompt-from-file ~/.chatgpt_prompts/devops.txt
```

**With gpt-cli (YAML config):**

```yaml
# ~/.config/gpt-cli/gpt.yml
assistants:
  code-review:
    model: gpt-4o
    temperature: 0.2
    messages:
      - role: system
        content: |
          You are performing a thorough code review. Focus on bugs,
          security issues, and performance. Be direct and specific.
  
  architect:
    model: gpt-4o
    temperature: 0.7
    messages:
      - role: system
        content: |
          You are a senior software architect. Help design scalable,
          maintainable systems. Consider trade-offs explicitly.
```

```bash
gpt code-review   # Uses the code review persona
gpt architect     # Uses the architect persona
```

**Build a prompt library:**

```
~/.chatgpt-prompts/
├── code-reviewer.txt
├── devops-engineer.txt
├── security-auditor.txt
├── technical-writer.txt
├── sql-optimizer.txt
└── debug-assistant.txt
```

Each file becomes a reusable, shareable, version-controllable tool. Commit them to a dotfiles repo and you have portable AI personas across every machine you work on.

---

### Tip 9: Create Multi-Provider Configurations

One of the most underused features of kardolus/chatgpt-cli is its ability to target multiple LLM providers from the same tool.

**Setup multiple configs:**

```
~/.chatgpt-cli/
├── config.yaml              # Default (OpenAI)
├── config.perplexity.yaml   # Perplexity for web search
├── config.azure.yaml        # Azure OpenAI for enterprise
└── config.llama.yaml        # Local LLaMA for offline
```

**config.yaml (OpenAI):**

```yaml
name: default
model: gpt-4o
max_tokens: 4096
context_window: 128000
url: https://api.openai.com
completions_path: /v1/chat/completions
```

**config.perplexity.yaml:**

```yaml
name: perplexity
model: llama-3.1-sonar-large-128k-online
url: https://api.perplexity.ai
completions_path: /chat/completions
```

**config.azure.yaml:**

```yaml
name: azure
model: gpt-4o
url: https://your-resource.openai.azure.com
completions_path: /openai/deployments/gpt-4o/chat/completions?api-version=2024-02-01
```

**Usage:**

```bash
# Default OpenAI query
chatgpt "Explain monads in Haskell"

# Use Perplexity for web-connected queries
chatgpt --target perplexity "What are the latest Rust language features in 2026?"

# Use Azure for enterprise-compliant queries
chatgpt --target azure "Analyze this quarterly report: $(cat Q1_report.csv)"

# Use local LLaMA for offline or private queries
chatgpt --target llama "Review this code for security issues: $(cat auth.py)"
```

**Why this matters:** Different providers excel at different tasks. Perplexity has live web access. Azure meets enterprise compliance requirements. Local models keep your data completely private. Having all of them accessible from the same tool, with the same syntax, is incredibly powerful.

---

### Tip 10: Leverage Thread-Based Context Management

Conversations in ChatGPT CLI tools aren't just ephemeral exchanges — they're persistent threads that you can manage, switch between, and resume.

**kardolus/chatgpt-cli thread management:**

```bash
# Work on multiple projects simultaneously
chatgpt --thread project-alpha "Design the database schema for a social media app"
chatgpt --thread project-beta "Create a REST API spec for an e-commerce platform"

# Go back to project alpha without losing context
chatgpt --thread project-alpha "Add a notifications table to the schema"

# Auto-create unique threads for each session
# In config.yaml:
# auto_create_new_thread: true
```

Thread history is stored as JSON files in `~/.chatgpt-cli/history/`. This means you can:

```bash
# List all your thread histories
ls ~/.chatgpt-cli/history/

# Search across conversations
grep -rl "database schema" ~/.chatgpt-cli/history/

# Export a thread for documentation
cat ~/.chatgpt-cli/history/project-alpha.json | jq '.messages[] | .content' > project-alpha-transcript.md
```

**Codex CLI session management:**

```bash
# Resume your last session
codex resume --last

# Browse all recent sessions
codex resume

# Resume a specific session by ID
codex resume abc123-def456

# Fork a session (branch from an existing conversation)
codex fork abc123-def456
```

**Pro tip:** Use threads as a form of project memory. Start a thread for each major project, and it becomes a running knowledge base that remembers all your architectural decisions, past debugging sessions, and implementation details.

---

### Tip 11: Use Code Mode for Clean Output

When you need code — not explanations, not markdown formatting, just clean, executable code — use the dedicated code flags. This strips all commentary and gives you pure output that you can directly redirect to files.

**ShellGPT code mode:**

```bash
# Generate clean Python code
sgpt --code "Implement a binary search tree in Python with insert, search, and delete methods" > bst.py

# Generate SQL
sgpt --code "Write a PostgreSQL query to find users who signed up this month but haven't made a purchase" > query.sql

# Generate a Dockerfile
sgpt --code "Create a multi-stage Dockerfile for a Go application with Alpine base" > Dockerfile

# Generate infrastructure code
sgpt --code "Write a Terraform module for an AWS VPC with public and private subnets" > main.tf
```

**Chain code generation with validation:**

```bash
# Generate, save, and syntax-check Python code
sgpt --code "Write a Flask API with CRUD endpoints for a todo app" > app.py && python -m py_compile app.py && echo "✅ Valid Python"

# Generate and lint JavaScript
sgpt --code "Write an Express.js middleware for request rate limiting" > rateLimit.js && npx eslint rateLimit.js

# Generate and apply SQL migration
sgpt --code "Write an ALTER TABLE migration to add created_at and updated_at to users table" > migration.sql && psql mydb < migration.sql
```

**The `-c` shorthand:**

```bash
# These are equivalent:
sgpt --code "fizzbuzz in rust"
sgpt -c "fizzbuzz in rust"
```

This is particularly powerful when combined with piping. You can feed in existing code and get modified code back, ready to save:

```bash
cat old_api.py | sgpt --code "Refactor this to use async/await throughout" > new_api.py
```

---

### Tip 12: Automate Batch File Processing

This is where CLI-based ChatGPT goes from "convenient" to "transformative." You can process entire directories of files in automated loops.

**Batch documentation generation:**

```bash
for file in src/*.py; do
    echo "Generating docs for $file..."
    sgpt --code "Add comprehensive Google-style docstrings to all functions and classes in this Python file: $(cat "$file")" > "${file%.py}_documented.py"
done
```

**Batch code review:**

```bash
for file in $(git diff --name-only HEAD~1); do
    echo "## Review: $file" >> code_review.md
    echo "" >> code_review.md
    cat "$file" | sgpt "Review this code for bugs, security issues, and improvements. Be concise." >> code_review.md
    echo -e "\n---\n" >> code_review.md
done
```

**Batch file translation:**

```bash
for file in docs/en/*.md; do
    filename=$(basename "$file")
    cat "$file" | sgpt "Translate this markdown document to Japanese. Preserve all markdown formatting." > "docs/ja/$filename"
    echo "✅ Translated: $filename"
done
```

**Batch notes refinement (kardolus CLI):**

```bash
for file in notes/*.md; do
    printf "\nEditing '%s'\n" "$file"
    {
        printf "Revise my notes. "
        printf "Use Markdown format. "
        printf "Revise the text to use a clear and informative style. "
        printf "Use newlines to keep line length less than 120 characters.\n\n"
        cat "${file}"
    } | chatgpt > "${file}.new"
    
    if [ $? -eq 0 ]; then
        mv "${file}.new" "${file}"
        echo "  ✅ Done"
    else
        rm -f "${file}.new"
        echo "  ❌ Failed"
    fi
done
```

**Important considerations for batch processing:**
- **Rate limits:** OpenAI's API has rate limits. Add `sleep 1` between requests if processing many files.
- **Cost awareness:** Each file is a separate API call. Estimate costs before processing hundreds of files.
- **Error handling:** Always check return codes and have fallback behavior.
- **Dry runs:** Test with 2-3 files before running on your entire codebase.

---

### Tip 13: Run an Agent Mode for Multi-Step Automation

Agent mode is the most advanced feature available in modern ChatGPT CLI tools. Instead of single-turn Q&A, the AI can plan, execute shell commands, inspect results, and iterate — all autonomously.

**kardolus/chatgpt-cli agent mode:**

```bash
chatgpt "Analyze the disk usage of /var and suggest which directories to clean up" \
    --agent \
    --agent-work-dir /var

# The agent will:
# 1. Run `du -sh /var/*` to inspect usage
# 2. Analyze the output
# 3. Identify the largest directories
# 4. Suggest specific cleanup commands
# 5. Wait for your approval before executing
```

**Agent safety controls:**

The agent operates within a policy sandbox. Key safety features include:
- **Work directory restrictions:** The agent can only read/write within the specified directory
- **Denied commands:** Certain dangerous commands are blocked by default
- **Budget limits:** You can set time, step, and token budgets
- **Approval gates:** The agent pauses for human approval before executing commands

```bash
chatgpt "Set up a Node.js project with Express, TypeScript, and ESLint" \
    --agent \
    --agent-work-dir ./my-new-project
```

**Codex CLI's native agent capabilities:**

Codex CLI is built as an agent from the ground up. When you run it in a repository:

```bash
cd my-project
codex "Add comprehensive error handling to all API endpoints"
```

Codex will:
1. Read your codebase to understand the structure
2. Identify all API endpoints
3. Add try-catch blocks, error logging, and proper HTTP status codes
4. Run your test suite to verify nothing broke
5. Show you the diffs for approval

**Plan mode for complex tasks:**

```bash
codex
# In the TUI:
/plan
# Codex will break your task into reviewable steps before making changes
```

---

### Tip 14: Integrate MCP Servers for External Tool Access

The Model Context Protocol (MCP) allows ChatGPT CLI tools to interact with external services — databases, APIs, cloud platforms — through a standardized interface.

**kardolus/chatgpt-cli MCP integration:**

```bash
# Call an MCP tool, inject results into conversation
chatgpt "What tasks are assigned to me?" \
    --mcp-url "https://mcp.asana.com/sse" \
    --mcp-tool "list_tasks"
```

**Codex CLI MCP configuration:**

```toml
# ~/.codex/config.toml
[mcp_servers.github]
url = "https://mcp.github.com"
enabled = true

[mcp_servers.postgres]
command = "npx"
args = ["-y", "@modelcontextprotocol/server-postgres", "postgresql://localhost/mydb"]
enabled = true
```

```bash
# Now Codex can query your database and GitHub directly
codex "Check the last 5 PRs on our repo and cross-reference with the tasks table in our database"
```

**Managing MCP servers in Codex CLI:**

```bash
codex mcp list          # List configured servers
codex mcp add github    # Add a new server
codex mcp remove github # Remove a server
```

MCP transforms your CLI tool from a text-in-text-out interface into a hub that can interact with your entire development infrastructure.

---

### Tip 15: Use Image and Audio I/O From the Terminal

Modern ChatGPT CLI tools support multimodal inputs — not just text.

**Image input with kardolus CLI:**

```bash
# Analyze an image
chatgpt --image screenshot.png "What error is shown in this screenshot?"

# Pipe an image (macOS with pngpaste)
pngpaste - | chatgpt "Describe what's in this image"

# Provide an image URL
chatgpt --image "https://example.com/diagram.png" "Explain this architecture diagram"
```

**Image generation:**

```bash
# Generate an image from a prompt
chatgpt --draw "A futuristic cityscape at sunset, cyberpunk style" --output cityscape.png
```

**Audio input and output:**

```bash
# Ask about audio content
chatgpt --audio meeting.mp3 "Summarize the key points discussed in this meeting"

# Transcribe audio
chatgpt --transcribe podcast.wav

# Text to speech
chatgpt --speak "Your deployment was successful" --output notification.mp3
```

**Practical use cases:**
- Screenshot a bug, pipe it to ChatGPT for instant analysis
- Generate placeholder images for prototypes
- Transcribe voice memos into structured notes
- Create audio notifications for long-running scripts

---

### Tip 16: Build Custom Functions for Repeated Tasks

ShellGPT supports custom function definitions that let the AI execute specific operations on your system. This bridges the gap between "AI suggestion" and "AI action."

**Creating a custom function:**

```python
# ~/.config/shell_gpt/functions/execute_shell.py
import subprocess
from pydantic import Field
from instructor import OpenAISchema

class Function(OpenAISchema):
    """
    Executes a shell command and returns the output.
    Use this to interact with the local system.
    """
    command: str = Field(..., description="The shell command to execute")

    class Config:
        title = "execute_shell_command"

    @classmethod
    def execute(cls, command: str) -> str:
        result = subprocess.run(
            command, shell=True, capture_output=True, text=True
        )
        return result.stdout + result.stderr
```

**Now the AI can autonomously interact with your system:**

```bash
sgpt "What files are in /tmp?"
# -> @FunctionCall execute_shell_command(command="ls /tmp")
# -> The /tmp folder contains: test.txt, cache/, session_data.json

sgpt "How much disk space is available?"
# -> @FunctionCall execute_shell_command(command="df -h /")
# -> Your root partition has 45GB free out of 100GB total
```

**More function ideas:**
- **Database query function:** Let the AI query your databases
- **HTTP request function:** Let the AI call APIs
- **File operation function:** Let the AI read and write specific files
- **System monitor function:** Let the AI check system health metrics

**Important safety note:** Custom functions give the AI the ability to execute actions on your system. Always review what functions you enable, restrict their scope, and consider using read-only functions first.

---

### Tip 17: Manage API Costs With Token Tracking

Using the API directly means you pay per token. Without tracking, costs can sneak up on you. Here's how to stay in control.

**chatGPT-shell-cli built-in cost tracking:**

When you exit a session with `/q`, it displays total tokens used and an estimated cost for that session based on the model's pricing. This is useful for real-time awareness.

**gpt-cli token tracking:**

gpt-cli prints token usage when combined with query mode, letting you monitor consumption in real-time.

**Manual tracking with a wrapper script:**

```bash
#!/bin/bash
# ~/bin/chatgpt-tracked
# Wrapper that logs all ChatGPT usage

LOG_FILE="$HOME/.chatgpt-usage.log"
TIMESTAMP=$(date -u +"%Y-%m-%dT%H:%M:%SZ")
PROMPT_CHARS=${#1}

# Run the actual command and capture output
OUTPUT=$(sgpt "$@" 2>&1)
OUTPUT_CHARS=${#OUTPUT}

# Rough token estimate (1 token ≈ 4 chars)
EST_TOKENS=$(( (PROMPT_CHARS + OUTPUT_CHARS) / 4 ))

# Log it
echo "$TIMESTAMP | tokens≈$EST_TOKENS | prompt_chars=$PROMPT_CHARS | $1" >> "$LOG_FILE"

# Display the output
echo "$OUTPUT"
```

**Cost-saving strategies:**

1. **Use the right model:** Not every query needs GPT-4. Use `gpt-4o-mini` for simple tasks:
   ```bash
   sgpt --model gpt-4o-mini "What is the capital of France?"
   ```

2. **Keep prompts concise:** Tokens are charged for both input and output. Don't paste your entire codebase when you only need one function reviewed.

3. **Use sessions wisely:** Long sessions accumulate context that's re-sent with every message. Start fresh sessions when switching topics.

4. **Set max_tokens:** Prevent runaway responses:
   ```yaml
   # config.yaml
   max_tokens: 1024
   ```

5. **Check your billing dashboard:** OpenAI provides detailed usage breakdowns at platform.openai.com.

---

### Tip 18: Chain Multiple CLI Tools Together

The real power emerges when you combine ChatGPT CLI tools with each other and with the broader Unix ecosystem.

**ChatGPT + jq + curl (API testing pipeline):**

```bash
# Generate a test request, execute it, analyze the response
sgpt --code "Write a curl command to POST a new user to localhost:3000/api/users" | bash | jq '.' | sgpt "Analyze this API response. Is the format correct?"
```

**ChatGPT + fzf (interactive selection):**

```bash
# Let AI suggest commands, use fzf to pick one
sgpt "List 10 useful Docker cleanup commands, one per line" | fzf --preview 'echo {}' | bash
```

**ChatGPT + watch (continuous monitoring):**

```bash
# Monitor and analyze a log file continuously
watch -n 60 'tail -20 /var/log/app.log | sgpt "Quick analysis: any issues?" 2>/dev/null'
```

**ChatGPT + xargs (parallel processing):**

```bash
# Review multiple files in parallel
find src/ -name "*.py" | xargs -I{} -P4 sh -c 'echo "=== {} ===" && cat {} | sgpt "Rate this code 1-10 and explain why"'
```

**ChatGPT + make (build system integration):**

```makefile
# Makefile
docs:
	@for f in src/*.py; do \
		cat $$f | sgpt --code "Generate markdown API documentation for this Python module" > docs/$$(basename $$f .py).md; \
	done

review:
	@git diff --staged | sgpt "Perform a thorough code review of these changes"

changelog:
	@git log --oneline $(shell git describe --tags --abbrev=0)..HEAD | sgpt "Generate a changelog from these git commits. Group by: Added, Changed, Fixed, Removed."
```

---

### Tip 19: Use REPL Mode for Interactive Debugging

REPL (Read-Eval-Print Loop) mode gives you a persistent, interactive AI session that's perfect for debugging complex issues.

**ShellGPT REPL mode:**

```bash
# Start an interactive session
sgpt --repl debug_session

>>> I'm getting a memory leak in my Node.js application
# AI responds with diagnostic questions

>>> Here's the heap snapshot: $(cat heap_snapshot.json | head -50)
# AI analyzes the data

>>> The app uses Express with MongoDB. Here's the connection code: $(cat db.js)
# AI identifies potential connection pool leaks

>>> exit
```

**Loading files for context:**

```bash
sgpt --repl code_review
>>> """
... Here's the code to review:
... $(cat src/auth/middleware.js)
... """
# AI provides comprehensive review

>>> What about the edge case where the token expires mid-request?
# AI dives deeper into the specific concern
```

**Multiline input mode:**

Many CLI tools support multiline input for pasting code blocks or longer prompts:

```bash
# chatGPT-shell-cli with multiline mode
chatgpt --multiline
# Use Alt+Enter or Esc+Enter to submit in multiline mode

# kardolus CLI multiline
chatgpt -m   # Toggle multiline mode
```

---

### Tip 20: Set Up Codex CLI for Agentic Coding

OpenAI's Codex CLI represents the cutting edge of terminal-based AI. It's not just a chatbot — it's a coding agent that reads, writes, and executes code in your repository.

**Installation and setup:**

```bash
npm install -g @openai/codex
codex     # First run: authenticate with ChatGPT or API key
```

**Basic usage:**

```bash
cd my-project
codex "Add input validation to all form handlers"
```

**Choosing approval modes:**

```bash
# Review every action (safest)
codex --approval-mode on-request "Refactor the database layer"

# Auto-approve reads, prompt for writes
codex --approval-mode auto-read "Analyze the codebase and suggest improvements"

# Full autonomy (use with caution)
codex --approval-mode never "Fix all ESLint errors"
```

**Non-interactive (exec) mode for scripts:**

```bash
# Run without the TUI — great for CI/CD
codex exec "Run the test suite and fix any failing tests"

# Pipe output as JSONL for processing
codex exec --json "List all TODO comments in the codebase"
```

**Model selection:**

```bash
# Use specific models
codex --model gpt-5.4              # Latest recommended
codex --model gpt-5.3-codex        # Optimized for coding
codex --model gpt-5.3-codex-spark  # Ultra-fast (Pro only)
```

**Using the plan mode:**

Within the Codex TUI, type `/plan` to enable plan mode. Codex will break complex tasks into reviewable steps before making any changes. This is incredibly valuable for large refactors or unfamiliar codebases.

**Session management:**

```bash
codex resume            # Browse recent sessions
codex resume --last     # Jump to most recent
codex resume <ID>       # Resume specific session
codex fork <ID>         # Branch from an existing session
```

**Custom instructions with CODEX.md:**

Create a `CODEX.md` file in your repo root to give Codex project-specific instructions:

```markdown
# CODEX.md
- This project uses TypeScript strict mode
- All API responses must follow our ResponseEnvelope format
- Use Prisma for database operations, never raw SQL
- Run `npm test` after making changes
- Follow the Angular commit message convention
```

Codex automatically reads and follows these instructions for every session in that repository.

---

### Tip 21: Create Bash Aliases and Wrapper Functions

Transform your most common ChatGPT CLI patterns into quick aliases and functions. This reduces a 50-character command to 3-4 characters.

**Essential aliases:**

```bash
# Add to your .bashrc or .zshrc

# Quick query
alias q='sgpt'
alias qq='sgpt --model gpt-4o-mini'   # Cheaper model for simple queries

# Shell command generation
alias cmd='sgpt --shell'
alias cmde='sgpt --shell --execute'

# Code generation
alias code='sgpt --code'

# Quick explanations
alias explain='sgpt "Explain in simple terms:"'
alias eli5='sgpt "Explain like I am five years old:"'
```

**Power functions:**

```bash
# Review any file
review() {
    cat "$1" | sgpt "Review this code. Focus on: bugs, security, performance, readability. Be specific."
}

# Generate tests for a file
testgen() {
    cat "$1" | sgpt --code "Generate comprehensive unit tests for this code using pytest"
}

# Explain a command
howto() {
    sgpt "Explain this command in detail, including each flag and argument: $*"
}

# Fix a broken command
fix() {
    echo "$*" | sgpt --shell "This command failed. Fix it."
}

# Commit with AI message
aicommit() {
    local msg=$(git diff --cached | sgpt "Write a conventional commit message. Subject line only, max 72 chars. No quotes.")
    git commit -m "$msg"
}

# Quick documentation
doc() {
    cat "$1" | sgpt "Generate comprehensive documentation for this code in markdown format" > "${1%.*}_docs.md"
    echo "📝 Documentation saved to ${1%.*}_docs.md"
}

# Security audit
audit() {
    cat "$1" | sgpt "Perform a security audit on this code. List vulnerabilities by severity: CRITICAL, HIGH, MEDIUM, LOW"
}

# Quick translation
translate() {
    local lang="${2:-Spanish}"
    echo "$1" | sgpt "Translate to $lang"
}
```

**Usage:**

```bash
review app.py
testgen utils.py
howto tar -czf archive.tar.gz --exclude=node_modules .
fix "git rebase --onto main feature" 
aicommit
doc server.js
audit auth.py
translate "Hello, how are you?" Japanese
```

---

### Tip 22: Secure Your API Keys Properly

Your API key is essentially a credit card to your OpenAI account. Treat it accordingly.

**Never do this:**

```bash
# ❌ BAD: Key in shell history
export OPENAI_API_KEY="sk-abc123..."

# ❌ BAD: Key in scripts committed to git
OPENAI_API_KEY="sk-abc123..."

# ❌ BAD: Key in plain text config files in repos
```

**Do this instead:**

**Option 1: Environment variable from a secure source**

```bash
# Use a .env file with restricted permissions
echo 'OPENAI_API_KEY=sk-your-key' > ~/.openai.env
chmod 600 ~/.openai.env

# Source it in your .bashrc
echo 'source ~/.openai.env' >> ~/.bashrc
```

**Option 2: System keychain (macOS)**

```bash
# Store in macOS keychain
security add-generic-password -s "openai-api-key" -a "$USER" -w "sk-your-key"

# Retrieve in .bashrc
export OPENAI_API_KEY=$(security find-generic-password -s "openai-api-key" -a "$USER" -w)
```

**Option 3: Pass (Unix password manager)**

```bash
# Store with pass
pass insert openai/api-key

# Use in .bashrc
export OPENAI_API_KEY=$(pass show openai/api-key)
```

**Option 4: 1Password CLI**

```bash
export OPENAI_API_KEY=$(op read "op://Personal/OpenAI/api-key")
```

**Additional security practices:**

- **Set billing limits** on your OpenAI account to prevent runaway charges
- **Use separate API keys** for different projects so you can revoke individually
- **Rotate keys periodically** — treat them like passwords
- **Never pipe sensitive data** (credentials, secrets, PII) to ChatGPT
- **Add `.env` to your global `.gitignore`**

---

### Tip 23: Use Local Models as a Fallback

When you need privacy, offline access, or want to avoid API costs entirely, local models are your answer.

**ShellGPT with Ollama:**

```bash
# Install Ollama
curl -fsSL https://ollama.ai/install.sh | sh
ollama pull llama3.1

# Configure ShellGPT for local models
# Edit ~/.config/shell_gpt/.sgptrc
DEFAULT_MODEL=llama3.1
API_BASE_URL=http://localhost:11434/v1
OPENAI_API_KEY=not-needed
```

**kardolus CLI with local models:**

```yaml
# ~/.chatgpt-cli/config.llama.yaml
model: llama3.1
url: http://localhost:11434
completions_path: /v1/chat/completions
```

```bash
chatgpt --target llama "Review this code for security issues"
```

**Codex CLI with local providers:**

```bash
codex --oss    # Uses configured local provider (Ollama or LM Studio)
```

```toml
# ~/.codex/config.toml
oss_provider = "ollama"   # or "lmstudio"
```

**When to use local vs API:**

| Use Case | Local Model | Cloud API |
|---|---|---|
| Sensitive/proprietary code | ✅ | ❌ |
| Offline environments | ✅ | ❌ |
| Complex reasoning tasks | ❌ | ✅ |
| Cost-sensitive high volume | ✅ | ❌ |
| Coding assistance | Depends | ✅ |
| Quick one-liners | ✅ | ✅ |

**Pro tip:** Set up a fallback chain in your shell:

```bash
ask() {
    if curl -s http://localhost:11434/api/tags > /dev/null 2>&1; then
        chatgpt --target llama "$@"
    else
        sgpt "$@"
    fi
}
```

This automatically uses your local model when Ollama is running and falls back to the API otherwise.

---

### Tip 24: Build a Personal Knowledge Pipeline

Combine ChatGPT CLI tools with your note-taking and knowledge management workflow to build a personal second brain.

**Auto-summarize bookmarked articles:**

```bash
#!/bin/bash
# summarize_bookmarks.sh
while IFS= read -r url; do
    echo "## $(date): $url" >> ~/knowledge/summaries.md
    curl -s "$url" | html2text | head -500 | sgpt "Summarize this article in 3 bullet points. Focus on actionable insights." >> ~/knowledge/summaries.md
    echo -e "\n---\n" >> ~/knowledge/summaries.md
done < ~/bookmarks_to_process.txt
```

**Daily learning journal generator:**

```bash
#!/bin/bash
# daily_review.sh — Run via cron at 9pm

TODAY=$(date +%Y-%m-%d)
JOURNAL="$HOME/knowledge/journal/$TODAY.md"

echo "# Daily Learning Review — $TODAY" > "$JOURNAL"
echo "" >> "$JOURNAL"

# Summarize today's git activity
echo "## Code Written Today" >> "$JOURNAL"
git log --since="today" --oneline --all 2>/dev/null | sgpt "Summarize today's development work based on these commits" >> "$JOURNAL"

# Summarize today's shell history
echo -e "\n## Terminal Activity" >> "$JOURNAL"
history | tail -50 | sgpt "Based on this shell history, what technical topics did I work on today? List the key areas." >> "$JOURNAL"

echo "📓 Journal saved: $JOURNAL"
```

**Study flashcard generator:**

```bash
generate_flashcards() {
    cat "$1" | sgpt "Create 10 Anki-style flashcards from this material. Format each as:
Q: [question]
A: [answer]
---" > "${1%.md}_flashcards.md"
}

# Usage:
generate_flashcards chapter3_kubernetes.md
```

**Meeting notes processor:**

```bash
process_meeting() {
    cat "$1" | sgpt "Process these meeting notes:
1. List all action items with owners and deadlines
2. Summarize key decisions made
3. List unresolved questions
4. Suggest follow-up agenda items for next meeting
Format as clean markdown." > "${1%.md}_processed.md"
}
```

---

### Tip 25: Create a Complete Developer Automation Toolkit

This final tip brings everything together into a cohesive, production-ready toolkit. Save this as a single file, source it in your `.bashrc`, and you'll have a complete AI-powered development environment.

```bash
#!/bin/bash
# ~/.ai-toolkit.sh
# Source this in your .bashrc: source ~/.ai-toolkit.sh

# ============================================
# Configuration
# ============================================
export AI_MODEL="${AI_MODEL:-gpt-4o}"
export AI_FAST_MODEL="${AI_FAST_MODEL:-gpt-4o-mini}"
export AI_LOG="$HOME/.ai-toolkit.log"

# ============================================
# Core Functions
# ============================================

# Smart query — uses fast model for simple questions
ai() {
    local query="$*"
    local word_count=$(echo "$query" | wc -w)
    if [ "$word_count" -lt 10 ]; then
        sgpt --model "$AI_FAST_MODEL" "$query"
    else
        sgpt --model "$AI_MODEL" "$query"
    fi
}

# ============================================
# Git Workflow
# ============================================

# AI-powered commit
gc() {
    if [ -z "$(git diff --cached --name-only)" ]; then
        echo "❌ No staged changes. Run 'git add' first."
        return 1
    fi
    local msg=$(git diff --cached | sgpt --model "$AI_FAST_MODEL" "Write a conventional commit message. Subject line only. Max 72 chars. No quotes or backticks.")
    echo "📝 Commit message: $msg"
    read -p "Commit? [Y/n/e(dit)] " confirm
    case $confirm in
        n|N) echo "Aborted." ;;
        e|E) git commit -e -m "$msg" ;;
        *)   git commit -m "$msg" ;;
    esac
}

# PR description generator
pr-desc() {
    local base="${1:-main}"
    git log "$base"..HEAD --oneline | sgpt "Generate a pull request description from these commits. Include: Summary, Changes Made, Testing Notes."
}

# ============================================
# Code Quality
# ============================================

# Quick code review
cr() {
    cat "$1" | sgpt "Code review. Focus: bugs, security, performance. Rate 1-10. Be specific with line references."
}

# Security audit
sec() {
    cat "$1" | sgpt "Security audit. List vulnerabilities by severity: CRITICAL, HIGH, MEDIUM, LOW. Include remediation steps."
}

# Generate tests
tests() {
    local framework="${2:-pytest}"
    cat "$1" | sgpt --code "Generate comprehensive unit tests using $framework. Include edge cases and error cases."
}

# Explain code
wtf() {
    cat "$1" | sgpt "Explain this code in detail. What does it do? How does it work? Any potential issues?"
}

# ============================================
# DevOps & System Admin
# ============================================

# Natural language to shell command
cmd() { sgpt --shell "$*"; }
cmdr() { sgpt --shell --execute "$*"; }

# Log analysis
logs() {
    local lines="${2:-50}"
    tail -"$lines" "$1" | sgpt "Analyze these logs. Find errors, anomalies, and patterns. Suggest fixes."
}

# Docker helper
dk() { sgpt --shell "docker: $*"; }

# Kubernetes helper
k8s() { sgpt --shell "kubectl: $*"; }

# ============================================
# Documentation
# ============================================

# Generate docs
docs() {
    cat "$1" | sgpt "Generate comprehensive markdown documentation for this code. Include: overview, functions, parameters, examples, and return values." > "${1%.*}_docs.md"
    echo "📝 Docs saved: ${1%.*}_docs.md"
}

# Generate README
readme() {
    {
        echo "Project structure:"
        find . -maxdepth 3 -not -path '*/\.*' -not -path '*/node_modules/*' | head -50
        echo -e "\nKey files:"
        for f in README.md package.json requirements.txt Cargo.toml go.mod; do
            [ -f "$f" ] && echo "--- $f ---" && cat "$f"
        done
    } | sgpt "Generate a professional README.md for this project. Include: badges, description, installation, usage, contributing, license."
}

# ============================================
# Learning & Research
# ============================================

# Explain a concept
learn() { sgpt "Explain $* to a programmer. Include: concept, why it matters, practical example, common pitfalls."; }

# Compare technologies
vs() { sgpt "Compare $1 vs $2 for software development. Include: strengths, weaknesses, use cases, performance, ecosystem."; }

# ============================================
# Productivity
# ============================================

# Summarize a file
tldr() { cat "$1" | sgpt "Summarize this in 5 bullet points. Focus on the most important information."; }

# Translate
tr() { echo "$1" | sgpt "Translate to ${2:-Spanish}"; }

# ============================================
# Aliases
# ============================================
alias q='ai'
alias ask='ai'
alias fix='sgpt --shell "Fix this command:"'

echo "🤖 AI Toolkit loaded. Type 'ai help' for available commands."
```

**Installation:**

```bash
# Save the script
curl -o ~/.ai-toolkit.sh https://raw.githubusercontent.com/yourusername/ai-toolkit/main/toolkit.sh

# Add to your shell
echo 'source ~/.ai-toolkit.sh' >> ~/.bashrc
source ~/.bashrc
```

**Daily usage examples:**

```bash
ai "What's the difference between a mutex and a semaphore?"
cmd "find files modified today"
cr app/auth.py
gc                    # AI-powered git commit
pr-desc main          # Generate PR description
logs /var/log/nginx/error.log 100
docs src/api/router.ts
learn "event sourcing"
vs "PostgreSQL" "MongoDB"
tldr long_report.pdf
```

---

## 📋 Cheat Sheet

Save this section as a quick reference card:

```
╔══════════════════════════════════════════════════════════════╗
║                   ChatGPT CLI CHEAT SHEET                    ║
╠══════════════════════════════════════════════════════════════╣
║                                                              ║
║  SHELLGPT (sgpt)                                             ║
║  ─────────────────                                           ║
║  sgpt "question"              # Quick query                  ║
║  sgpt -s "task"               # Generate shell command       ║
║  sgpt -s -e "task"            # Generate and execute         ║
║  sgpt -c "task"               # Generate code only           ║
║  sgpt --chat NAME "msg"       # Named chat session           ║
║  sgpt --repl NAME             # Interactive REPL             ║
║  cat file | sgpt "prompt"     # Pipe input                   ║
║  Ctrl+L                       # Shell integration hotkey     ║
║                                                              ║
║  KARDOLUS CLI (chatgpt)                                      ║
║  ──────────────────────                                      ║
║  chatgpt "question"           # Quick query                  ║
║  chatgpt --thread NAME "msg"  # Threaded conversation        ║
║  chatgpt --target NAME "msg"  # Use specific provider        ║
║  chatgpt --prompt FILE "msg"  # Load prompt from file        ║
║  chatgpt --image IMG "msg"    # Analyze image                ║
║  chatgpt --agent --agent-work-dir . "task"  # Agent mode     ║
║  cat file | chatgpt "prompt"  # Pipe input                   ║
║                                                              ║
║  CODEX CLI (codex)                                           ║
║  ─────────────────                                           ║
║  codex                        # Interactive TUI              ║
║  codex "task"                 # Start with a task            ║
║  codex exec "task"            # Non-interactive mode         ║
║  codex resume                 # Resume past session          ║
║  codex resume --last          # Resume most recent           ║
║  codex --model MODEL          # Specify model                ║
║  /plan                        # Toggle plan mode (in TUI)    ║
║  /model                       # Switch model (in TUI)        ║
║  /clear                       # Clear conversation           ║
║  /copy                        # Copy last output             ║
║                                                              ║
║  COMMON PATTERNS                                             ║
║  ───────────────                                             ║
║  git diff | sgpt "commit msg" # AI commit messages           ║
║  cat log | sgpt "find errors" # Log analysis                 ║
║  sgpt -c "code" > file.py     # Code to file                ║
║  cat code | sgpt "review"     # Code review                  ║
║                                                              ║
╚══════════════════════════════════════════════════════════════╝
```

---

## 🔧 Troubleshooting

### "API key not found" or authentication errors

```bash
# Verify your key is set
echo $OPENAI_API_KEY

# Test it directly
curl https://api.openai.com/v1/models \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -H "Content-Type: application/json"

# Common fixes:
# 1. Key might have leading/trailing whitespace
export OPENAI_API_KEY=$(echo $OPENAI_API_KEY | tr -d '[:space:]')

# 2. Key might not be sourced in current shell
source ~/.bashrc

# 3. For Codex CLI: re-authenticate
codex login
```

### Rate limiting errors

```bash
# Add delays between batch requests
for file in *.py; do
    cat "$file" | sgpt "Review this code"
    sleep 2    # Respect rate limits
done

# Check your rate limits
curl https://api.openai.com/v1/models \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -v 2>&1 | grep "x-ratelimit"
```

### Responses cut off or too short

```bash
# Increase max tokens
sgpt --model gpt-4o "Your long prompt here"

# In config files:
# max_tokens: 4096

# For kardolus CLI:
chatgpt --set-max-tokens 4096 "Your prompt"
```

### Local model not responding

```bash
# Check if Ollama is running
curl http://localhost:11434/api/tags

# If not, start it
ollama serve

# Check available models
ollama list

# Pull a model if needed
ollama pull llama3.1
```

### Shell integration not working

```bash
# Reinstall integration
sgpt --install-integration

# Restart your shell completely (not just source)
exec $SHELL

# Check if the integration lines are in your shell config
grep -n "sgpt" ~/.bashrc ~/.zshrc
```

### Slow response times

If you're experiencing high latency, there are several possible causes and fixes:

```bash
# Test raw API latency
time curl -s https://api.openai.com/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -d '{"model":"gpt-4o-mini","messages":[{"role":"user","content":"Hi"}],"max_tokens":5}'

# If latency is high, try switching to a different model
sgpt --model gpt-4o-mini "quick question"

# Enable streaming if not already enabled (most tools do this by default)
# Streaming shows tokens as they arrive rather than waiting for the full response
```

Common causes of slowness include large context windows (long chat sessions accumulate tokens), complex prompts with multiple files piped in, network latency (especially if you're behind a corporate proxy), and server-side load during peak hours. For the fastest possible response times, use `gpt-4o-mini` for simple queries, keep your prompts concise, start fresh sessions instead of continuing long threads, and use streaming mode which is typically the default in most CLI tools.

### Encoding issues with piped input

If you're seeing garbled output or encoding errors when piping files:

```bash
# Force UTF-8 encoding
cat problematic_file.txt | iconv -f ISO-8859-1 -t UTF-8 | sgpt "Analyze this text"

# Strip non-printable characters
cat binary_mixed_file | tr -cd '[:print:]\n' | sgpt "What does this output contain?"

# Handle Windows line endings
cat windows_file.txt | tr -d '\r' | sgpt "Process this file"
```

### Permission denied errors on Linux

Some Linux distributions restrict global pip installs. If you encounter permission errors during installation:

```bash
# Option 1: Use pipx (recommended for CLI tools)
pipx install shell-gpt

# Option 2: Use a virtual environment
python -m venv ~/.ai-env
source ~/.ai-env/bin/activate
pip install shell-gpt

# Add to .bashrc so the tool is always available
echo 'source ~/.ai-env/bin/activate' >> ~/.bashrc
```

### Model not available errors

If a model you're trying to use returns an error:

```bash
# List available models for your account
sgpt --list-models    # ShellGPT
chatgpt -l            # kardolus CLI

# Check if your API key has access to the model
# GPT-4 and newer models may require a paid account with sufficient credits
# Check your account status at platform.openai.com
```

---

## 🤝 Contributing

Found a new trick? Have a better workflow? Contributions are welcome!

1. **Fork** the repository
2. **Create** a feature branch: `git checkout -b tip/your-new-tip`
3. **Write** your tip following the existing format
4. **Test** all code examples
5. **Submit** a pull request

**Contribution guidelines:**
- Every code example must be tested and working
- Include the specific tool(s) each tip applies to
- Explain *why* a technique is useful, not just *how* to do it
- Add cost/performance considerations where relevant

---

## 🧠 Advanced Patterns & Philosophies

### The Composability Principle

The most important idea in this entire guide isn't any single tip — it's the philosophy behind all of them. Unix was built on the principle that small, focused tools should be composable through standard interfaces (text streams via stdin/stdout). ChatGPT CLI tools respect this principle perfectly.

When you internalize composability, you stop thinking about "what can this tool do?" and start thinking about "what pipeline can I build?" Here's an example of the composability mindset in action:

**Problem:** "I need to understand why our API latency spiked yesterday."

**Non-composable approach:** Open ChatGPT in a browser, manually paste logs, read the response, then manually look up metrics.

**Composable approach:**

```bash
{
  echo "=== API Latency Metrics ==="
  curl -s "https://prometheus.internal/api/v1/query_range?query=http_request_duration_seconds" | jq '.data.result[0].values | .[-20:]'
  
  echo "=== Error Logs During Spike ==="
  journalctl -u api-server --since "yesterday 14:00" --until "yesterday 16:00" | grep -i error | tail -30
  
  echo "=== Deployment Events ==="
  kubectl get events --sort-by=.metadata.creationTimestamp | tail -15
  
  echo "=== Resource Usage ==="
  kubectl top pods -n production --sort-by=memory | head -10
} | sgpt "Correlate this data to explain our API latency spike. Identify the root cause, the timeline of events, and recommend preventive measures."
```

This single pipeline pulls data from four different sources, combines them into one context, and asks for correlated analysis. No browser tabs. No copy-pasting. No context-switching. One command, one answer.

### The Prompt Engineering Mindset

Using ChatGPT from the CLI forces better prompt engineering habits than the web interface. Why? Because you type commands deliberately. There's no temptation to "just send it and see." You naturally write more precise, structured prompts.

**Principles for CLI prompts:**

1. **Be specific about output format.** When piping to files or other tools, you need predictable output:
   ```bash
   sgpt "List the top 5 security risks. Format as: RISK_LEVEL | DESCRIPTION | MITIGATION. One per line. No headers."
   ```

2. **Constrain the response length.** Terminal output should be scannable:
   ```bash
   sgpt "Explain OAuth2 in exactly 3 sentences."
   ```

3. **Specify the persona when it matters:**
   ```bash
   sgpt "As a PostgreSQL DBA with 15 years of experience, review this query for performance: $(cat query.sql)"
   ```

4. **Use negative constraints to prevent unwanted output:**
   ```bash
   sgpt --code "Write a Python function to parse CSV files. No comments. No docstrings. No type hints. Just the minimal working code."
   ```

5. **Chain for quality:** Use a first pass for generation and a second pass for refinement:
   ```bash
   sgpt --code "Write a rate limiter in Python" | sgpt "Review this code and output an improved version with better error handling"
   ```

### Building Your Personal AI Infrastructure

The terminal users who get the most value from ChatGPT CLI aren't using it for one-off questions. They've built entire personal infrastructure around it. Here's what that looks like at scale:

**Layer 1: Shell Configuration**
Your `.bashrc`/`.zshrc` contains aliases, functions, and environment setup. This is your command vocabulary.

**Layer 2: Script Library**
A `~/bin/ai/` directory containing specialized scripts for recurring workflows: code review pipelines, documentation generators, log analyzers, deployment assistants.

**Layer 3: Cron Jobs**
Scheduled automations that run without your intervention: daily log summaries, weekly dependency audit reports, monthly cost analysis of your cloud infrastructure.

**Layer 4: CI/CD Integration**
GitHub Actions, GitLab CI, or Jenkins pipelines that use ChatGPT CLI tools for automated code review, documentation generation, changelog creation, and test generation on every pull request.

**Layer 5: Project-Level Configuration**
Each repository has its own prompt files and context files with project-specific conventions, tech stack details, and coding standards. Your AI assistant understands each project without you re-explaining the setup every time.

This layered approach means the AI isn't an external tool you occasionally reach for — it's woven into the fabric of how you work. Every git commit gets a better message. Every code review catches more issues. Every log file gets analyzed in seconds. The compound effect over weeks and months is enormous.

### Cost Optimization Deep Dive

For developers using ChatGPT CLI tools daily, understanding the cost model is essential for sustainable long-term use.

**Token estimation rules of thumb:**
- 1 token is roughly 4 characters in English (or about 0.75 words)
- A typical code file of 200 lines is approximately 2,000-4,000 tokens
- A detailed prompt with context is typically 500-2,000 tokens
- A typical response is 200-1,000 tokens

**Optimization strategies:**

Use model tiering aggressively. Not every task needs the same model:

```bash
# Tier 1: Simple facts, translations, formatting → gpt-4o-mini
alias quick='sgpt --model gpt-4o-mini'

# Tier 2: Code review, debugging, analysis → gpt-4o
alias think='sgpt --model gpt-4o'
```

Minimize redundant context. In long chat sessions, the entire conversation history is sent with every message. This means message 20 in a conversation is sending the full context of all 19 previous messages plus the new one. If you're exploring a new topic, start a fresh session instead of continuing an old one.

Cache expensive operations. If you're running the same analysis on the same file repeatedly during iterative development, save the results:

```bash
review_cached() {
    local hash=$(md5sum "$1" | cut -d' ' -f1)
    local cache="$HOME/.ai-cache/$hash.review"
    if [ -f "$cache" ]; then
        cat "$cache"
    else
        mkdir -p "$HOME/.ai-cache"
        cat "$1" | sgpt "Code review. Focus: bugs, security, performance." | tee "$cache"
    fi
}
```

### Performance Benchmarks: CLI vs Web Interface

For those who need hard numbers to justify the switch:

**Total workflow time for "review a code file":**
- Web interface: approximately 45 seconds (open tab, paste code, read response)
- CLI: approximately 5 seconds (`cr myfile.py` and streaming begins)
- Time saved per review: approximately 40 seconds
- With 20 reviews/day: roughly 13 minutes saved daily

**Total workflow time for "generate a shell command":**
- Web interface plus manual terminal switch: approximately 30 seconds
- ShellGPT with Ctrl+L: approximately 3 seconds
- Time saved per command: approximately 27 seconds
- With 30 commands/day: roughly 13.5 minutes saved daily

**Compounded daily savings:** 25-30 minutes of pure mechanical time, plus the immeasurable benefit of maintaining flow state by never leaving the terminal.

---

## 🗺️ Ecosystem Map

The ChatGPT CLI tool landscape is broader than most people realize. Here's a comprehensive map:

**Official Tools:**
- **Codex CLI** (`@openai/codex`) — OpenAI's official coding agent. Rust-based, supports agent mode, multi-agent, session resumption, MCP integration.
- **OpenAI Python SDK CLI** (`openai`) — The official API client. Lower-level, but supports all endpoints including fine-tuning and embeddings.

**Major Community Tools:**
- **ShellGPT** (`shell-gpt` / `sgpt`) — The most popular Python-based CLI. Shell integration, function calling, code mode.
- **kardolus/chatgpt-cli** — Go-based multi-provider CLI. Agent mode, MCP, image/audio, threading.
- **gpt-cli** (`kharvd/gpt-cli`) — Python CLI supporting both OpenAI and Claude. Configurable assistants, extended thinking mode.
- **chatGPT-shell-cli** (`0xacx/chatGPT-shell-cli`) — Pure bash. Zero dependencies beyond curl. Great for restricted environments.

**Specialized Tools:**
- **aider** — AI pair programming from the terminal. Integrates with git for automatic commits.
- **Warp** — Modern terminal with built-in AI features (commercial product).
- **GitHub Copilot CLI** — GitHub's terminal tool for command and code suggestions.
- **Claude Code** — Anthropic's CLI for coding with Claude models.

**Complementary Tools:**
- **Ollama** — Run local LLMs. Works as a backend for most ChatGPT CLI tools.
- **LM Studio** — GUI plus server for local models. Alternative to Ollama.
- **glow** — Terminal markdown renderer. Pairs perfectly with AI-generated markdown output.
- **fzf** — Fuzzy finder. Combine with AI output for interactive selection.

---

## 📚 Further Reading & Resources

**Official Documentation:**
- [OpenAI API Reference](https://platform.openai.com/docs/api-reference)
- [Codex CLI Documentation](https://developers.openai.com/codex/cli/)
- [ShellGPT GitHub Repository](https://github.com/TheR1D/shell_gpt)
- [kardolus/chatgpt-cli GitHub](https://github.com/kardolus/chatgpt-cli)

**Community Resources:**
- [Awesome ChatGPT Prompts](https://github.com/f/awesome-chatgpt-prompts) — Prompt engineering repository
- [OpenAI Cookbook](https://cookbook.openai.com/) — Official examples and patterns

**Learning Paths:**
- **New to the terminal:** Start with Tip 1 (choose your tool), Tip 2 (piping), and Tip 3 (shell commands). These three alone will transform your workflow.
- **Intermediate user:** Focus on Tip 8 (prompt files), Tip 12 (batch processing), and Tip 21 (aliases). These systematize your usage.
- **Advanced user:** Dive into Tip 13 (agent mode), Tip 14 (MCP), Tip 20 (Codex CLI), and Tip 25 (full toolkit). These unlock autonomous AI workflows.

---

## ⭐ Star This Repo

If this guide helped you, please **star the repository.** Every star helps other developers discover these techniques and spend less time in browser tabs.

**Share it:** If you know someone who uses ChatGPT but hasn't tried it from the terminal, send them this link. It might permanently change how they work.

---

## 📜 License

MIT License — use freely, share widely, and build upon it.

---

<p align="center">
  <strong>Built with ☕ and terminal obsession.</strong><br>
  <em>Stop alt-tabbing. Start piping.</em>
</p>

<p align="center">
  <a href="#️-chatgpt-cli--the-ultimate-power-users-bible">⬆ Back to top</a>
</p>
