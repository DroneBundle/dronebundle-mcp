# DroneBundle MCP Server

Connect Claude, ChatGPT, Claude Code, Gemini CLI, Cursor or VS Code to your [DroneBundle](https://dronebundle.com) workspace. Ask about your drone operation in plain language, and have the assistant do the work: create jobs, assign pilots, update statuses, record flights and log incidents. Projects, jobs, flights, pilots, equipment, maintenance, safety, clients and invoices, all from one chat.

The server is hosted by DroneBundle. It signs in with your own DroneBundle account, sees and changes only what that account can, and your assistant asks you before each change.

| | |
|---|---|
| **Server URL** | `https://api.dronebundle.com/v1/mcp` |
| **Transport** | Streamable HTTP |
| **Sign-in** | OAuth with your DroneBundle account (email and password, or Continue with Google) |
| **Tools** | 89: 66 that look things up and 23 that make changes |
| **Plans** | Included on every DroneBundle plan |

There is nothing to install and no keys to copy. You add the server URL to your assistant, sign in, and approve.

## What is DroneBundle?

DroneBundle is operations software for commercial drone teams. It keeps client projects and jobs, pilot scheduling, flight logs (including DJI Dock flights synced from DJI FlightHub 2), drone maps, equipment and maintenance, safety records, clients and invoices in one workspace.

## Connect Claude

DroneBundle is listed in [Claude's connector directory](https://claude.ai/directory/dronebundle).

1. Open [DroneBundle in Claude's directory](https://claude.ai/directory/dronebundle) and add it.
2. Sign in with your DroneBundle account and approve the connection.

You can also add it by address: in Claude's connector settings, choose **Add custom connector** and paste `https://api.dronebundle.com/v1/mcp`.

## Connect ChatGPT

DroneBundle is listed in [ChatGPT's app directory](https://chatgpt.com/plugins/plugin_asdk_app_6a9ad2da2cec8191b217961781bec648) under Business & Operations.

1. Open the [DroneBundle app in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6a9ad2da2cec8191b217961781bec648) and click **Connect**.
2. Sign in with your DroneBundle account and approve the connection.

## Connect Claude Code

```bash
claude mcp add --transport http dronebundle https://api.dronebundle.com/v1/mcp
```

Then type `/mcp` in Claude Code, pick `dronebundle` and sign in when your browser opens.

## Connect Gemini CLI

```bash
gemini extensions install https://github.com/DroneBundle/dronebundle-mcp
```

Then sign in when Gemini CLI opens your browser.

## Connect Cursor

Add the server to `~/.cursor/mcp.json`, then sign in when Cursor asks.

```json
{
  "mcpServers": {
    "dronebundle": { "url": "https://api.dronebundle.com/v1/mcp" }
  }
}
```

## Connect VS Code

With GitHub Copilot, add the server to `.mcp.json` in your project folder, or to `~/.copilot/mcp-config.json` to use it in every project, then sign in when VS Code asks.

```json
{
  "mcpServers": {
    "dronebundle": { "type": "http", "url": "https://api.dronebundle.com/v1/mcp" }
  }
}
```

## Other MCP clients

Any client that supports remote MCP servers over Streamable HTTP with OAuth sign-in can connect with `https://api.dronebundle.com/v1/mcp`. It registers itself automatically (dynamic client registration), so there is no client ID to set up.

## What you can ask

- Give me an overview of my workspace.
- Which active jobs don't have a pilot assigned?
- Which flights are scheduled this week, and who is flying them?
- Which pilots are available on Friday?
- Show me the latest flights on the Hudson Bridge job and who flew them.
- Summarize equipment maintenance and call out anything overdue.
- Show me the high and critical safety risks.
- What is the weather at the North Roof job site right now?

## What you can have it do

- Create a weekly roof inspection job in the Riverside project, starting Monday.
- Assign Sam and Alex to Friday's bridge survey.
- Mark the 6am flight as not flown because of weather.
- Move the Harbor project to In Progress.
- Report a safety incident: hard landing at the north site, no injuries.
- Post in the Riverside project discussion that the client approved the flight plan.
- Add a jobs by status chart to the Overview dashboard.

## Tools

### Look things up

These tools only read, and are marked `readOnlyHint: true`.

| Area | Tools |
|---|---|
| Workspace | `workspace_overview`, `search`, `recent_activity`, `workspace_filter_options`, `workspace_storage`, `list_statuses` |
| Projects and jobs | `list_projects`, `get_project`, `get_project_access`, `get_project_discussion`, `list_jobs`, `get_job` |
| Flights | `list_flights`, `get_flight`, `list_flight_reports`, `list_flight_approvals`, `list_approved_flights` |
| Pilots and scheduling | `list_pilots`, `get_pilot`, `get_pilot_assignments`, `get_pilot_availability`, `get_shift_presets`, `get_pilot_shift_plan`, `get_shift_coverage` |
| Team | `list_team`, `get_team_member` |
| Equipment and maintenance | `list_equipment`, `get_equipment`, `list_assigned_equipment`, `get_equipment_assignments`, `maintenance_overview`, `list_maintenance_schedules`, `get_maintenance_schedule`, `list_maintenance_records`, `get_maintenance_record` |
| Safety | `list_risks`, `get_risk`, `list_incidents`, `get_incident`, `safety_audit_overview`, `list_audits`, `get_audit` |
| Drone maps | `list_scans`, `get_scan` |
| Clients and CRM | `list_client_companies`, `get_client_company`, `get_client_company_access`, `list_clients`, `get_client`, `get_company`, `list_deals`, `get_deal`, `crm_stats` |
| Invoices | `list_invoices`, `get_invoice` |
| Documents and files | `list_documents`, `get_document`, `list_project_files`, `list_job_files` |
| Dashboards | `get_dashboards`, `run_dashboard_query` |
| Weather and airspace | `get_weather`, `list_job_weather_locations`, `check_airspace` |
| Help Center | `list_help_articles`, `read_help_article` |

### Make changes

These tools are marked `readOnlyHint: false`, so your assistant asks you before running them.

| Area | Tools |
|---|---|
| Projects | `create_project`, `update_project_details`, `update_project_status`, `archive_project`, `park_project`, `star_project`, `post_project_message`, `export_project` |
| Jobs | `create_job`, `update_job_details`, `update_job_status`, `update_job_equipment`, `assign_pilots_to_job` |
| Flights | `record_flight_outcome`, `review_flight` |
| Equipment and maintenance | `create_equipment`, `assign_equipment_to_pilots`, `retire_equipment`, `report_equipment_problem`, `log_maintenance` |
| Safety | `log_incident`, `create_risk` |
| Dashboards | `edit_dashboard` |

## Access and security

- **Signs in as you.** Your assistant gets exactly the access your DroneBundle account has, in the workspace you approve. A change runs with your permissions, the same as if you made it in DroneBundle.
- **Asks before changes.** Tools that change something are marked as such, and your assistant asks you before each one. Some assistants let you always allow a tool; check its settings if you want to approve every change.
- **No deletes.** No tool deletes records, and archiving a project can be undone.
- **Admins and project managers.** Workspace admins and project managers can connect an assistant. A custom role can connect if it is given access, and then only gets the tools its permissions allow.
- **Talks to DroneBundle only.** Your assistant sends what each tool needs to `api.dronebundle.com`. No DroneBundle code runs on your computer.
- **No shared keys.** Each connection uses its own sign-in, and you can disconnect it at any time from your assistant or from DroneBundle.

## Free airspace check

[DroneBundle Airspace](https://github.com/DroneBundle/dronebundle-airspace-mcp) is a separate, free MCP server with no sign-in that tells any assistant whether a drone can fly at a place. This server already includes the same `check_airspace` tool.

## Links

- [DroneBundle](https://dronebundle.com)
- [AI Connectors](https://dronebundle.com/ai-connectors): what an assistant can reach and how to connect it
- [Drone MCP server guide](https://dronebundle.com/blog/drone-mcp-server)
- [Privacy policy](https://dronebundle.com/privacy)
- [Support](https://dronebundle.com/support)
- Listed in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=com.dronebundle/mcp) as `com.dronebundle/mcp` and on [Glama](https://glama.ai/mcp/connectors/com.dronebundle/mcp)

This repository documents the hosted server. The server itself runs on DroneBundle's infrastructure.
