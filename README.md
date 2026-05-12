# Cloud Sessions Demo (Python + uv)

This folder demonstrates how `--remote` works (Claude Code on the web).

## Quick start:

1. **From this directory, send a task to the cloud:**
   ```bash
   cd /Users/bshirazi/Workspace/ccode-sandbox/remote-env-demo
   claude --remote "Run cloud_app.py and show results"
   ```

2. **What happens:**
   - Claude bundles your Python project
   - Clones it in Anthropic's cloud VM
   - Runs your code there (not on your machine)
   - You can close your laptop—session keeps running
   - Check progress with `/tasks` or at claude.ai/code

3. **See cloud environments (optional):**
   ```bash
   claude
   /remote-env
   ```
   This shows/configures your cloud environment.

## What to try in the cloud:

- `"Run pytest and fix any failures"`
- `"Install requests and fetch data from an API"`
- `"Run the analysis pipeline overnight"`
- `"Generate a report and commit it"`

## Key differences from /remote-control:
- ✅ Code runs in cloud VM, not your laptop
- ✅ Close your laptop, session keeps running
- ✅ Great for long compute (builds, tests, deployments)
- ❌ No access to local files or MCP servers
- ❌ Requires GitHub OR local bundling

## Environment setup:

The cloud VM has Python 3.x pre-installed. You can:
- Use `uv` or `pip` to install packages (via pyproject.toml or setup script)
- Run pytest, black, mypy, etc.
- Clone repos and work with git
- Use Docker if needed
