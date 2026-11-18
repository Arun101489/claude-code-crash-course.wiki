# Claude Code + OpenRouter (DeepSeek V4 Flash) Setup Guide

## Step 1: Install Claude Code

```bash
npm install -g @anthropic-ai/claude-code
```

---

## Step 2: Create an OpenRouter API Key

- Create an OpenRouter account.
- Generate an API key (`sk-or-v1-...`).
- Add credits if you're using paid models.

---

## Step 3: Configure Claude Code to Use OpenRouter

Add the following environment variables to your `~/.zshrc` or `~/.bashrc`:

```bash
export OPENROUTER_API_KEY="sk-or-v1-..."

export ANTHROPIC_BASE_URL="https://openrouter.ai/api"
export ANTHROPIC_AUTH_TOKEN="$OPENROUTER_API_KEY"
export ANTHROPIC_API_KEY=""
```

Restart your terminal after saving the changes.

---

## Step 4: Map Claude Model Classes to DeepSeek V4 Flash

```bash
export ANTHROPIC_DEFAULT_HAIKU_MODEL="deepseek/deepseek-v4-flash"
export ANTHROPIC_DEFAULT_SONNET_MODEL="deepseek/deepseek-v4-flash"
export ANTHROPIC_DEFAULT_OPUS_MODEL="deepseek/deepseek-v4-flash"
```

(Optional) Configure Claude Code sub-agents to use the same model:

```bash
export CLAUDE_CODE_SUBAGENT_MODEL="deepseek/deepseek-v4-flash"
```

---

## Step 5: Clear Any Existing Anthropic Login

If you've previously logged into Claude Code using Anthropic, run:

```text
/logout
```

Then restart Claude Code to avoid authentication conflicts.

---

## Step 6: Launch Claude Code and Verify

Start Claude Code:

```bash
claude
```

Inside Claude Code, run:

```text
/status
```

Verify that:

- **Anthropic Base URL** is `https://openrouter.ai/api`
- **Auth Token** is `ANTHROPIC_AUTH_TOKEN`

Finally, send a prompt and open the **OpenRouter Activity** dashboard to confirm the request is being processed by:

```text
deepseek/deepseek-v4-flash
```