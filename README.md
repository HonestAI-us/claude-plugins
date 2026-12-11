# HonestAI plugins for Claude

This repository contains the Claude plugin packages for PeopleOps, SalesOps, and MarketingOps. Each plugin contains skill entry points that request the approved workflow from its own MCP gateway. Microsoft Entra authenticates the user, the gateway verifies the provisioned account, and Supabase role permissions determine which workflows the user may retrieve.

| Plugin | Workflows | Claude workspace connector | Try in chat |
| --- | --- | --- | --- |
| [PeopleOps](plugins/peopleops-claude/) | 18 HR workflows for hiring, onboarding, employee documentation, and daily HR operations | **SA Enterprise MCP Gateway** | `/daily-hr-brief` |
| [SalesOps](plugins/salesops-claude/) | 1 SDR Assistant workflow for prospect research, private outreach drafts, and reporting | **HonestAI SalesOps Gateway** | `/sdr-assistant` |
| [MarketingOps](plugins/marketingops-claude/) | 6 workflows for ad monitoring, brand content, inbound leads, leadership planning, leadership articles, and website and SEO reporting | **HonestAI MarketingOps Gateway** | `/brand-content` |

SalesOps and MarketingOps produce private drafts, reports, and handoffs on Claude. Actions such as sending, publishing, scheduling, changing CRM records, and spending remain human handoffs.

## Install and test on claude.ai

1. Deploy the corresponding gateway from its own deployment project. Set `PUBLIC_BASE_URL` to that gateway's HTTPS origin and register the origin plus `/auth/callback` as a Web redirect URI in Microsoft Entra. Use `APP_ENV=staging` for Microsoft sign-in followed by the provisioned gateway account check.
2. In Claude **Organization settings → Connectors**, add the matching connector from the table as a custom web connector. Use that gateway's full HTTPS `/mcp` URL and OAuth automatic registration (DCR).
3. In Claude **Plugins**, upload the matching plugin ZIP manually. Connect the gateway, complete Microsoft sign-in and account verification, then enable the connector in a new chat.
4. Run the example command with test data. Check that Claude calls `get_authorized_workflow` on the matching gateway. Repeat with a restricted test account and confirm Claude stops when access is denied.

## MCP configuration

Each plugin folder has a `.mcp.json` with HTTP transport and the `mcp.read` OAuth scope. PeopleOps uses the URL in [its MCP configuration](plugins/peopleops-claude/.mcp.json). Before using the [SalesOps MCP configuration](plugins/salesops-claude/.mcp.json) or [MarketingOps MCP configuration](plugins/marketingops-claude/.mcp.json), replace the PeopleOps endpoint currently in each file with the matching gateway's HTTPS `/mcp` URL and use a distinct server key. For claude.ai, enter the deployed URL directly in the workspace connector settings.

## Package layout

Each plugin folder contains `.claude-plugin/plugin.json` for metadata, `.mcp.json` for MCP configuration, `skills/` for workflow entry points, and `assets/` for the plugin icon. The corresponding gateway projects hold the server code, deployment settings, protected procedures, and Supabase migrations.
