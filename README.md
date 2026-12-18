# Meridian plugin for Grok Build

Official plugin for [Meridian](https://www.meridian4pm.com), the PMBOK-aligned project
management office platform. Connect Grok to your Meridian workspace and ask about your
dashboard, projects, work items, cycles, requirements, risks, milestones, change requests, status
reports, stakeholders, retrospectives, access reviews and timesheets, or log your time, run your
timer, update work items and save status reports without leaving your editor.

Maintained by Meridian (WireApps Ltd).

## What's included

| Component | Path | Purpose |
| --- | --- | --- |
| MCP server | `.mcp.json` (Grok Build TUI, Claude Code), `mcp.json` (Grok Build desktop app, formerly Cursor) | Connects to the hosted Meridian MCP server over HTTP |
| Skill | `skills/meridian/SKILL.md` | Tells the agent which tool fits which question, and how to write safely |
| Manifests | `.grok-plugin/plugin.json`, `.claude-plugin/plugin.json`, `.cursor-plugin/plugin.json` | Plugin metadata |

Cursor was renamed Grok Build on 30 November 2026. The same plugin installs in the Grok Build
TUI, the Grok Build desktop app (formerly Cursor) and Claude
Code. Keep `.mcp.json` and `mcp.json`
identical, and the three manifests on the same version.

The plugin has no hooks, no commands, no local scripts and no dependencies.

## Requirements

- A Meridian organization on a paid plan.
- An organization admin has turned on **MCP connections** in Settings, Integrations.
- To log time or save status reports, the admin has also turned on **write access** for MCP
  connections. Saving status reports is for Admins and Scrum Masters.
- Your role is not Guest.

## Connecting

Install the plugin, then start a session. On the first call Grok opens your browser to sign in
to Meridian and shows an Allow page listing what the connection can do. Read access is always
included. Every app is offered the same access: everything your role and organization allow.
The write permissions (log time, save status reports) are ticked by default; untick them for a
read-only connection.

You can see and disconnect every connected app in Meridian under Settings, Integrations,
Connected apps. Changing your Meridian password disconnects them all.

## Tools

139 tools on production (Meridian 1.4). Read tools use the `read:core` scope. Some groups appear only when
that part of Meridian is switched on for your organization (work items, requirements, Pages, test management,
delivery reports, code mode, earned value).

Read:

| Area | Tools | Who |
| --- | --- | --- |
| Projects and milestones | `list_projects`, `get_project`, `list_milestones` | Every role that can connect |
| Risks and change requests | `get_risk_register`, `list_change_requests` | Every role that can connect |
| Status reports | `get_status_report` | Every role that can connect |
| Your time | `list_time_entries`, `get_timesheet_summary`, `list_time_projects`, `list_time_tags` | Admins can also read time across the whole organization. |
| Team status | `get_team_status` | Admins only. |
| Team directory | `list_resources` | Every role that can connect |
| Your dashboard | `get_my_dashboard` | Every role that can connect |
| Who is away | `list_leave` | Every role that can connect |
| Earned value | `get_evm_metrics` | Admins only, on the Team plan or higher, once earned value is switched on. |
| My access | `get_my_access` | Every role that can connect |
| Your running timer | `get_active_timer` | Every role that can connect |
| Status report context | `get_status_report_context` | Admins and Scrum Masters. |
| Stakeholders | `list_stakeholders`, `get_stakeholder` | Every role that can connect |
| Retrospectives and action items | `list_retrospectives`, `get_retrospective`, `list_retro_action_items` | Every role that can connect |
| Access matrix and reviews | `get_access_matrix`, `get_access_review_status`, `get_access_entry_history` | Every role that can connect |
| Scripts across several lookups | `search_meridian_api`, `run_meridian_script` | Every role except Guests, with a standard read connection. Available only once Meridian switches it on. |
| Work items | `list_work_items`, `get_work_item`, `search_work_items`, `list_work_item_states`, `list_saved_views`, `run_saved_view`, `list_comments`, `list_notifications`, `list_cycles`, `get_cycle_board`, `get_branch_name`, `get_work_item_prompt`, `list_my_work_items`, `list_attachments`, `get_attachment`, `list_work_item_activity`, `list_work_item_imports` | When work items are switched on for your Meridian. |
| Project members and labels | `list_project_members`, `list_labels`, `get_project_membership_report` | The project access report is for Admins only. |
| Requirements | `list_responsibility_roles`, `list_requirements`, `get_requirement`, `get_traceability_matrix` | When requirements are switched on for your Meridian. Product roles need Products switched on. |
| Pages | `list_pages`, `get_page`, `list_page_versions`, `list_page_comments`, `list_page_reviews`, `list_my_page_approvals` | When Pages are switched on for your Meridian. |
| Tests | `list_test_cases`, `get_test_case`, `list_test_plans`, `list_test_runs`, `get_test_run`, `get_requirement_coverage`, `get_test_report` | When test management is switched on for your Meridian. |
| Delivery reports | `get_control_chart`, `get_cycle_report`, `get_velocity`, `get_cumulative_flow`, `get_created_vs_resolved` | Paid plans, when delivery reports are switched on for your Meridian. |

Write (all need the organization's writes switch):

| Area | Tools | Scope | Who |
| --- | --- | --- | --- |
| Log and edit your time | `create_time_entry`, `update_time_entry` | `write:time-tracking` | Admins, Scrum Masters and Members. Needs the writes switch. |
| Run your timer | `start_timer`, `update_active_timer`, `stop_timer`, `discard_timer` | `write:time-tracking` | Admins, Scrum Masters and Members. Needs the writes switch. |
| Save a status report | `create_status_report` | `write:status-reports` | Admins and Scrum Masters. Needs the writes switch. |
| Feedback | `report_meridian_issue` | `read:core` | Every role except Guests, with a standard read connection. Needs the writes switch. |
| Create and update work items | `create_work_item`, `update_work_item`, `archive_work_item`, `restore_work_item`, `add_link`, `remove_link`, `add_project_members`, `move_work_item`, `create_work_item_state`, `update_work_item_state`, `copy_work_item_states_from_project`, `add_sub_work_item`, `set_parent`, `add_relation`, `remove_relation`, `mark_duplicate`, `bulk_update_work_items`, `undo_bulk_update`, `add_comment`, `reply_to_comment`, `edit_own_comment`, `mark_notifications_read`, `subscribe_to_work_item`, `unsubscribe_from_work_item`, `create_cycle`, `update_cycle`, `complete_cycle`, `convert_to_work_item`, `upload_attachment`, `delete_attachment` | `write:work-items` | Admins, Scrum Masters and Members, when work items are switched on. Needs the writes switch. |
| Requirements | `assign_responsibility_role`, `unassign_responsibility_role`, `create_requirement`, `update_requirement`, `add_requirement_link`, `remove_requirement_link`, `add_requirement_source`, `remove_requirement_source`, `pull_requirements`, `release_requirement`, `supersede_requirement` | `write:requirements` | Admins and Scrum Masters, when requirements are switched on. Needs the writes switch and the requirements permission. |
| Page comments | `add_page_comment`, `reply_to_page_comment`, `edit_own_page_comment`, `resolve_page_comment` | `write:requirements` | Admins, Scrum Masters and Members, when Pages are switched on. Needs the writes switch. |
| Tests | `create_test_case`, `update_test_case`, `create_test_plan`, `update_test_plan`, `create_test_run`, `add_cases_to_run`, `assign_run_cases`, `record_test_result`, `raise_bug_from_failure`, `link_test_requirement`, `unlink_test_requirement`, `mark_test_coverage_reviewed`, `complete_test_run` | `write:tests` | Admins, Scrum Masters and Members (completing a run and closing a plan: Admins and Scrum Masters), when test management is switched on. Raising a bug also needs work items. Needs the writes switch. |

Writes can be previewed first (`dryRun`), a retry never creates a duplicate, and edits refuse to
overwrite a change made since you last looked.

### Actions that reach other people or remove data

With the writes switch on, and only with the write permissions you keep ticked on the Allow page:

- **Send**: comments, @mentions, assigning a work item and changing its state notify teammates in
  Meridian (`create_work_item`, `add_sub_work_item`, `convert_to_work_item`, `update_work_item`,
  `move_work_item`, `bulk_update_work_items`, `mark_duplicate`, `add_comment`, `reply_to_comment`,
  `edit_own_comment`), and by email where work item emails are on. Page comments and @mentions notify the
  people mentioned and the people in the thread (`add_page_comment`, `reply_to_page_comment`,
  `edit_own_page_comment`). `raise_bug_from_failure` notifies the bug's assignee. With test management on,
  `update_requirement` notifies the owners of test cases that verify a requirement whose text changed.
  `report_meridian_issue` emails a problem report, with your email and role, to the Meridian team.
- **Publish**: `create_status_report` publishes the report at once under your name to everyone who can see
  the project.
- **Delete**: `delete_attachment` permanently deletes a file attached to a work item, and `edit_own_comment`
  with `attachmentIds` deletes your comment's files left out of the list. `remove_link`, `remove_relation`,
  `remove_requirement_link`, `remove_requirement_source` and `unlink_test_requirement` remove one link,
  relation or source. `discard_timer` throws away your running timer. `copy_work_item_states_from_project`
  replaces the states of a project that has no work items.
- **Change access**: `add_project_members` (Admins and Scrum Masters) adds workspace members to a project,
  which lets them see it where your organization limits people to their projects.
  `assign_responsibility_role` also adds the person to the project.

There are no tools that delete a project, work item, comment, saved time entry, status report, page or test
case, approve or reject a change request or a page, invite people or change anyone's workspace role or permissions, take payment, or
move a work item to another project. Full list with who may use each tool:
https://www.meridian4pm.com/mcp-server

The skill asks the agent to preview with `dryRun` and confirm with you before any write.
Every tool is limited to your own organization and your role's permissions in Meridian. Calls
are rate limited and recorded in your organization's audit log.

Meridian calls the time-boxed delivery period a cycle (from Meridian 1.3). The older tool names
`list_sprints`, `get_sprint_board` and `complete_sprint` still work as aliases of `list_cycles`,
`get_cycle_board` and `complete_cycle`, with the same arguments and results.

## Other AI apps

Meridian works with any app that connects to a remote MCP server: Claude, ChatGPT, Codex CLI,
Gemini CLI, VS Code with GitHub Copilot, Pi, Hermes Agent and more. Setup steps for each:
https://www.meridian4pm.com/mcp-server

## Network endpoints

All traffic goes to one host, `www.meridian4pm.com`, over HTTPS:

| Endpoint | Used for |
| --- | --- |
| `https://www.meridian4pm.com/api/mcp` | MCP requests (JSON-RPC over HTTP) |
| `https://www.meridian4pm.com/.well-known/oauth-protected-resource` | OAuth discovery |
| `https://www.meridian4pm.com/.well-known/oauth-authorization-server` | OAuth discovery |
| `https://www.meridian4pm.com/oauth/authorize` | Sign-in and Allow page (in your browser) |
| `https://www.meridian4pm.com/api/oauth/register` | Client registration (RFC 7591) |
| `https://www.meridian4pm.com/api/oauth/token` | Token exchange and refresh |
| `https://www.meridian4pm.com/api/oauth/revoke` | Token revocation |

## Credentials

The plugin ships no secrets and asks for no API keys or environment variables. Sign-in uses
OAuth 2.1 with PKCE. Grok stores the access token (valid for 1 hour) and refresh token itself.
Tokens are bound to `https://www.meridian4pm.com/api/mcp` and are revoked when you disconnect
the app in Meridian or change your password.

## Support

Email [info@meridian4pm.com](mailto:info@meridian4pm.com) or open an issue in this repository.

## License

[MIT](LICENSE)
