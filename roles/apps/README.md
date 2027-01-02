# apps

Installs the `closure-log` YouTrack app, attaches and enables it for each selected project, and configures its global
Slack settings.

## Usage

```yaml
roles:
  - role: jpe_ansible.youtrack.apps
    vars:
      youtrack_apps_url: https://youtrack.example.com
      youtrack_apps_token: "{{ lookup('ansible.builtin.env', 'YOUTRACK_API_KEY') }}"
      youtrack_apps_projects: [DEMO]
      youtrack_apps_closure_log_channel: C0123456789
      youtrack_apps_closure_log_slack_token: "{{ lookup('ansible.builtin.env', 'SLACK_BOT_TOKEN') }}"
```

## Inputs

| Variable | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `youtrack_apps_url` | str | Yes | None | Base URL of the YouTrack server. |
| `youtrack_apps_token` | str | Yes | None | YouTrack permanent token. Passed to the CLI through `YOUTRACK_TOKEN`, never an argument. |
| `youtrack_apps_projects` | list of str | No | `null` | Project short names to configure. Unset reads all projects; an empty list configures none. |
| `youtrack_apps_cli_package` | str | No | `@jetbrains/youtrack-apps-tools@1.0.3` | npm package and version for the YouTrack apps CLI. |
| `youtrack_apps_closure_log_channel` | str | Yes | None | Slack channel ID for closure messages. |
| `youtrack_apps_closure_log_slack_token` | str | Yes | None | Slack bot token stored in the app's secret setting. |

The role renders and validates the app package locally, uploads it, reads which projects use the app, and
attaches and enables `closure-log` where needed. It uses the CLI package selected by `youtrack_apps_cli_package` and
requires Node.js and npm on the Ansible controller.

The CLI reads `YOUTRACK_HOST` and `YOUTRACK_TOKEN` from the command environment and maps them into its connection
configuration ([source][cli-env]). The `settings-set` command accepts a JSON string and parses that argument directly
([command flags][cli-settings], [parser][settings-parser]); it has no settings file or stdin input. The Slack token is
therefore passed in the `--settings` process argument. The Ansible task uses `no_log: true` to keep it out of task
output.

[cli-env]: https://github.com/JetBrains/youtrack-apps/blob/6694369f2025f64581998a03c0f4cc09e055a47f/packages/apps-tools/src/cli/index.ts#L160-L163
[cli-settings]: https://github.com/JetBrains/youtrack-apps/blob/6694369f2025f64581998a03c0f4cc09e055a47f/packages/apps-tools/src/cli/index.ts#L80
[settings-parser]: https://github.com/JetBrains/youtrack-apps/blob/6694369f2025f64581998a03c0f4cc09e055a47f/packages/apps-tools/src/cli/commands/settings.ts#L57-L62

## Slack message

When an issue becomes resolved, the app posts one line in this format:

`:lock: <ISSUE_URL|ISSUE_ID> <summary> → <new State name> · by <current user login> · reason: <newest comment added in this change, or "none"> ·`
`<DUP_URL|dup of DUP_ID>`

The duplicate segment points to the kept issue when the resolving issue has an outward `duplicates` link. The summary and comment text escape
`&`, `<`, and `>`; the newest comment added in the resolving change is capped at 200 characters. A Slack failure is
written with `console.warn` and does not block resolving the issue.

## Permissions

The YouTrack token needs **Update App Content** or **Low-level Admin Write** to upload the app, plus **Update Project**
to attach and enable it for projects. Updating an existing app requires **Update App Content** in every active project
where it is attached, unless the account has **Low-level Admin Write**. See
[App Authentication](https://www.jetbrains.com/help/youtrack/devportal/apps-authentication.html).
