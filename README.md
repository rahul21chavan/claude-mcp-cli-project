# Anthropic GenAI: CLI chat project

Course project files for a command-line chat application built with the Anthropic Claude API, including an MCP (Model Context Protocol) client and server.

## Contents

The project is stored as a single archive, `cli_project_COMPLETE.zip`. It contains:

- `main.py`: entry point
- `core/`: CLI chat loop, Claude client wrapper and tool handling
- `mcp_client.py` / `mcp_server.py`: MCP client and server
- `pyproject.toml` / `uv.lock`: dependencies, managed with [uv](https://github.com/astral-sh/uv)

## Run locally

```bash
unzip cli_project_COMPLETE.zip -d cli_project
cd cli_project
uv sync
# add your ANTHROPIC_API_KEY to a .env file
uv run main.py
```

## Tech stack

Python · Anthropic Claude API · Model Context Protocol (MCP) · uv
