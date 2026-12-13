# projects

Creates declared YouTrack projects and updates their name, description, leader or archived state when those values
differ. Projects are matched by `short_name`; an existing short name is never changed, and projects are never deleted.

## Usage

```yaml
roles:
  - role: jpe_ansible.youtrack.projects
    vars:
      youtrack_url: https://youtrack.example.com
      youtrack_api_key: "{{ lookup('ansible.builtin.env', 'YOUTRACK_API_KEY') }}"
      projects_declared:
        - short_name: DEMO
          name: Demonstration Project
          leader: example-leader
          description: Example project
          archived: false
```

## Inputs

| Variable | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `youtrack_url` | str | Yes | None | Base URL of the YouTrack server, for example `https://youtrack.example.com`. No trailing slash. |
| `youtrack_api_key` | str | Yes | None | Permanent token of a user with project administration access. Sent as a bearer token and never printed. |
| `youtrack_validate_certs` | bool | No | `true` | Verify the server certificate. Set to `false` only for a test server with a self-signed certificate. |
| `projects_declared` | list of dict | No | `[]` | Projects to ensure. An empty list changes nothing. |

Each entry of `projects_declared` has:

- `short_name` (str, required): the project short name used to find an existing project. It is never changed.
- `name` (str, required): the project display name.
- `leader` (str, required): the login of an existing YouTrack user. It must match exactly one user.
- `description` (str, optional): the project description. Default `""`.
- `archived` (bool, optional): whether the project is archived. Default `false`.

## Behavior

- Reads every page of the project list before making changes.
- Resolves each declared leader by login and uses the user id returned by YouTrack.
- Creates a missing project with its name, short name, leader and description. If `archived` is `true`, archives the
  new project in a follow-up update.
- Updates only differing name, description, leader and archived fields of an existing project.
- Rejects duplicate short names before any API request. It resolves a project's leader before writing that project and
  stops if the login does not match exactly one user.
- Never renames a project's short name or deletes a project.
- In check mode, reports each project creation, archive or update it would make and sends no write request.

## Testing

The behavior tests use a local WireMock stub and do not contact a YouTrack server. See the repository's Molecule
`behavior` scenario.
