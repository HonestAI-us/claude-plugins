# HonestAI PeopleOps for Claude

PeopleOps adds 18 HR workflow skills to claude.ai. Each skill retrieves its procedure through the **SA Enterprise MCP Gateway** workspace connector. Microsoft Entra signs in the employee, and the gateway checks the employee's Supabase role and workflow grant on every call. The plugin ZIP contains skill entry points. The Vercel gateway stores and serves the protected procedures.

## Deploy and install

1. Import [HonestAI-us/claude-peopleops-plugin](https://github.com/HonestAI-us/claude-peopleops-plugin) into the Vercel team that will own the new project. Configure Production on `main` using the [Vercel deployment guide](docs/10-vercel-deployment.md).
2. Set `PUBLIC_BASE_URL` to the new project's production HTTPS origin. Register that origin plus `/auth/callback` as a **Web** redirect URI in Microsoft Entra. Use `APP_ENV=staging` for Microsoft sign-in followed by the provisioned app password, and set `PEOPLEOPS_ENABLED=true`. [Microsoft Entra setup](docs/13-entra-authentication.md)
3. In the Claude workspace, configure the **SA Enterprise MCP Gateway** connector with the new origin plus `/mcp` and **OAuth → Automatic registration (DCR)**. Verify an authenticated client can see `get_authorized_workflow` before uploading the ZIP. [Claude installation and pilot checks](docs/16-peopleops-claude.md)
4. Build and upload the ZIP for the new origin. The current production gateway uses the following build command.

```cmd
python scripts\build_peopleops_claude.py --check --zip --gateway-url "https://claude-peopleops-plugin-jviz.vercel.app/mcp"
```

Upload the newly built `dist\peopleops-claude.zip` in **claude.ai → Plugins → Add → Upload plugin**. The ZIP uses the workspace connector configured in step 3.

## Local tests on Windows

From the repository root in Command Prompt:

```cmd
py -3.11 -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.lock.txt
.venv\Scripts\python.exe scripts\build_peopleops_claude.py --check
.venv\Scripts\python.exe -m pytest -m "not live"
```

To start the local gateway, copy `.env.example` to `.env` if you do not already have one, supply test credentials, set `PEOPLEOPS_ENABLED=true` to test workflow retrieval, and run `.venv\Scripts\python.exe -m app.main`. Open [local health](http://localhost:8000/health) to verify it starts. For an interactive browser sign-in, register `http://localhost:8000/auth/callback` in the test Entra app and use a provisioned pilot account.

## Repository layout

| Path | Contains |
| --- | --- |
| `app/` | MCP gateway, Entra OAuth proxy, Supabase authorization, audit, and the protected workflow bundle |
| `plugins/peopleops-claude/` | Generated skill entry points and MCP configuration for Claude Code |
| `scripts/build_peopleops_claude.py` | Generates the entry points and builds the upload ZIP |
| `migrations/` | Supabase control database schema and PeopleOps grants |
| `tests/` | Package, gateway, auth, and workflow tests |

## Guides

- [Vercel deployment and troubleshooting](docs/10-vercel-deployment.md)
- [Claude plugin installation and pilot checks](docs/16-peopleops-claude.md)
- [PeopleOps workflows, authorization, and rollback](docs/12-peopleops-workflows.md)
- [Microsoft Entra sign-in and account linking](docs/13-entra-authentication.md)
- [Provision a gateway user](HOW-TO-ADD-A-USER.md)
- [Supabase database setup](docs/04-supabase-database-design.md)

The [ChatGPT setup guide](docs/06-chatgpt-integration-guide.md) and [Auth0 cutover runbook](docs/15-entra-cutover-runbook.md) document the earlier deployment.
