# group_project_roles

Ensures named YouTrack groups hold named YouTrack roles in the declared projects. The role adds missing assignments and never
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
| `youtrack_api_key` | str | Yes | None | Permanent token with the YouTrack service scope. Sent as a bearer token and never logged. |
| `youtrack_validate_certs` | bool | No | `true` | Verify the server certificate. Set to `false` only for a test server with a self-signed certificate. |
| `group_project_roles_declared` | list of dict | No | `[]` | YouTrack group, role and project assignments to ensure. |

Each declaration has `group` (str, required), the exact YouTrack group name; `role` (str, required), the exact YouTrack role
name; and `project` (str, required), the project short name.

## Behavior and permissions

- Looks up exactly one YouTrack group, role and project for each declaration; it stops when a lookup is missing,
  ambiguous or malformed.
- Reads every page of roles, projects and assignments at the project's exact scope, stopping rather than acting on a
  partial list over 10000 entries.
- Adds a project role for a group only when the same group and role are not already assigned in that project. Existing
  and undeclared assignments are left unchanged.
- In check mode, reads current state and reports each missing assignment without making a request that changes the
  server.
- Every request that sends the API key suppresses task output.
- The token must include the YouTrack service scope, and its account must have Low-level Admin or project admin rights.

The role uses the YouTrack REST API at `{{ youtrack_url }}/api`, including `/groups`, `/roles`,
`/admin/projects` and `/assignedRoles`.
