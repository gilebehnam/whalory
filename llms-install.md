# Installing the Whalory MCP server (for AI agents such as Cline)

These steps install Whalory's local MCP server. It runs on the user's machine over stdio, uses only the Python standard library, needs no API key and makes no network calls. It exposes 6 tools for English and Persian (Farsi) copy: `lint_text`, `lint_file`, `check_final`, `get_playbook`, `get_reference_section` and `profile_lookup`.

## Requirements

- Python 3.8 or later (`python3 --version`; on Windows `python --version` or `py --version`)
- git

No `pip install` is needed.

## Steps

1. Clone the repository into a folder the user chooses, for example their MCP servers folder:

   ```bash
   git clone https://github.com/gilebehnam/whalory.git
   ```

2. Add the server to the MCP settings file (for Cline: `cline_mcp_settings.json`). Replace `/ABSOLUTE/PATH/TO/whalory` with the full path of the cloned folder, and `/ABSOLUTE/PATH/TO/PROJECT` with the folder whose files the linters may read (usually the user's project). Use `python` instead of `python3` on Windows. On Windows use forward slashes or escaped backslashes.

   ```json
   {
     "mcpServers": {
       "whalory": {
         "command": "python3",
         "args": [
           "/ABSOLUTE/PATH/TO/whalory/skills/whalory/scripts/mcp_server.py",
           "--root",
           "/ABSOLUTE/PATH/TO/PROJECT"
         ],
         "env": {
           "PYTHONUTF8": "1",
           "PYTHONIOENCODING": "utf-8"
         },
         "disabled": false,
         "autoApprove": []
       }
     }
   }
   ```

   `--root` limits file access: `lint_file` and `profile_lookup` read only inside that folder.

3. Restart the MCP servers, then check the install by calling `lint_text` with `{"text": "This is truly a game-changing, revolutionary product."}`. It returns findings such as puffery.

## Notes for the agent

- Optional environment variable `WHALORY_LANG` (`fa`, `en` or `auto`) sets the default output language.
- All tools are read-only. Persian text is right-to-left; the linters handle it, so pass it unchanged.
- For the full writing method (the skill, writer and blind-editor agents), install the Claude Code plugin or the agent skill instead: `npx skills add gilebehnam/whalory`. See [docs/INSTALL.md](docs/INSTALL.md).
- To update later: `git pull` in the folder.

More: [README](README.md) · [whalory.com](https://whalory.com) · Whalory is made by [Whalya](https://github.com/whalya-studio).
