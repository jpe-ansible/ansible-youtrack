# group_project_roles

Ensures named Hub groups hold named Hub roles in the declared projects. The role adds missing assignments and never
removes existing ones. For example, it can open a sandbox project to the built-in `All Users` group.

## Usage

```yaml
- name: Give all users project viewer access to the sandbox
  hosts: localhost
  gather_facts: false
  vars:
    youtrack_url: https://youtrack.example.com
    youtrack_api_key: "{{ lookup('ansible.builtin.env', 'YOUTRACK_API_KEY') }}"
    group_project_roles_declared:
      - group: All Users
        role: Project Viewer
        project: DEMO
  roles:
    - jpe_ansible.youtrack.group_project_roles
```

## Inputs

| Variable | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `youtrack_url` | str | Yes | None | Base URL of the YouTrack server, for example `https://youtrack.example.com`. No trailing slash. |
| `youtrack_api_key` | str | Yes | None | Permanent token of a Hub administrator. Sent as a bearer token and never logged. |
| `youtrack_validate_certs` | bool | No | `true` | Verify the server certificate. Set to `false` only for a test server with a self-signed certificate. |
| `group_project_roles_hub_url` | str | No | `{{ youtrack_url }}/hub/api/rest` | Hub REST base URL. No trailing slash. |
| `group_project_roles_declared` | list of dict | No | `[]` | Hub group, role and project assignments to ensure. |

Each declaration has `group` (str, required), the exact Hub group name; `role` (str, required), the exact Hub role
name; and `project` (str, required), the project short name.

## Behavior and permissions

- Looks up exactly one Hub group, Hub role and Hub project for each declaration; it stops when a lookup is missing,
  ambiguous or malformed.
- Reads every page of the group's project role assignments and stops rather than acting on a partial list over 10000
  entries.
- Adds only missing group role assignments. Existing and undeclared assignments are left unchanged.
- In check mode, reads current state and reports each missing assignment without making a request that changes the
  server.
- Every request that sends the API key suppresses task output.

This role follows the Hub project lookup used by `service_users`. YouTrack 2026.1 and later no longer returns YouTrack
projects from the Hub `/projects` endpoint; see the [Hub REST API migration guide][hub-migration].

[hub-migration]: https://www.jetbrains.com/help/youtrack/devportal/hub-rest-api-migration.html
