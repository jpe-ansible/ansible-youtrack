# service_users

Ensures declared YouTrack Hub service users exist and have the specified global or project roles. New users are created
with a login and full name, without password credentials. Role assignments are removed only when that user is declared
with exclusive: true.

## Usage

```yaml
- name: Prepare the automation account
  hosts: localhost
  gather_facts: false
  vars:
    youtrack_url: https://youtrack.example.com
    youtrack_api_key: "{{ lookup('ansible.builtin.env', 'YOUTRACK_API_KEY') }}"
    service_users_declared:
      - login: svc-example
        full_name: Example Automation
        roles:
          - role: Project Viewer
            project: DEMO
  roles:
    - jpe_ansible.youtrack.service_users

- name: Create the automation token
  hosts: localhost
  gather_facts: false
  vars:
    youtrack_url: https://youtrack.example.com
    youtrack_api_key: "{{ lookup('ansible.builtin.env', 'YOUTRACK_API_KEY') }}"
    service_tokens_declared:
      - login: svc-example
        name: example-automation
  roles:
    - jpe_ansible.youtrack.service_tokens
```

The service user role runs before `service_tokens` so the account exists before a token is created.

## Inputs

| Variable | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `youtrack_url` | str | Yes | None | Base URL of the YouTrack server, for example `https://youtrack.example.com`. No trailing slash. |
| `youtrack_api_key` | str | Yes | None | Permanent token of a Hub administrator. Sent as a bearer token and never logged. |
| `service_users_youtrack_api_key` | str | No | `{{ youtrack_api_key }}` | YouTrack API credential for project-scoped role assignments. |
| `youtrack_validate_certs` | bool | No | `true` | Verify the server certificate. Set to `false` only for a test server with a self-signed certificate. |
| `service_users_hub_url` | str | No | `{{ youtrack_url }}/hub/api/rest` | Hub REST base URL. No trailing slash. |
| `service_users_declared` | list of dict | No | `[]` | Service users and the roles they must hold globally or in project scopes. |
| `service_users_declared[].exclusive` | bool | No | false | Opt in to removing assignments not listed for this user. |

Each `service_users_declared` entry has `login` (str, required), `full_name` (str, required), `exclusive` (bool,
optional, default false), and `roles` (list, required). Set `exclusive: true` only when the declared roles are the
complete intended role set for that service user. Each role entry has `role` (str, required), the exact Hub role name
for a global assignment or YouTrack role name for a project assignment, and `project` (str, optional), the project
short name. Omit `project` to assign the role in the global project.

`teams` (list of str, optional) names projects by short name; the user joins each project's team, which also makes
issues restricted to that team visible to the user. A team's members inherit its roles, so the run stops before adding
any membership when one of the teams holds a role with a delete permission, unless `roles` declares that same role
globally for the user. Memberships are never removed.

## Outputs

| Fact | Type | Description |
| --- | --- | --- |
| `service_users_created` | list of str | Logins created during this run. |

## Behavior and permissions

- Looks up users by exact login and creates missing users with `login` and `name` only. No password is set.
- Adds only missing declared role assignments.
- For a user with `exclusive: true`, removes global Hub and project-scoped YouTrack role assignments not declared for
  that exact user. Other users and groups are not selected for removal.
- In check mode, reports each assignment it would remove and sends no removal request.
- Users without `exclusive: true` keep every existing role assignment.
- Project-scoped roles are assigned through the YouTrack REST API; global roles remain assigned through Hub.
- Reads every page of a user's project roles and stops rather than acting on a partial list over 10000 entries.
- The Hub token needs `Create User`, `Read User Full`, `Read Role`, and `Read Project Basic` permissions to create users,
  resolve global roles and the global project, and add or remove global assignments.
- Project-scoped assignments use the YouTrack REST API and `service_users_youtrack_api_key` for user, role, project, and
  assignment lookups, creation, and removal.
- Every request that sends the API key suppresses task output.

## References

- [Hub users](https://www.jetbrains.com/help/youtrack/devportal/HUB-REST-API_Users.html)
- [Create a Hub user](https://www.jetbrains.com/help/youtrack/devportal/HUB-REST-API_Users_Create-New-User.html)
- [Add a project role to a Hub user](https://www.jetbrains.com/help/youtrack/devportal/HUB-REST-API_Users_Add-New-ProjectRole.html)
