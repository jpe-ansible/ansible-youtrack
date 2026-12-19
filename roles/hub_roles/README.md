# hub_roles

Creates dedicated YouTrack roles from existing YouTrack roles and synchronizes their permissions. A target receives every
permission held by its source role except permissions named in `deny`. Existing target permissions outside that set are
removed. The role writes only to the target role named by `name`; it never changes the source role named by `copy_from`.

This role uses the YouTrack REST API access-management endpoints, available in YouTrack 2026.1 and later. Hub and YouTrack
have separate permission models, and their roles and permissions are not fully mirrored.

## Usage

```yaml
roles:
  - role: jpe_ansible.youtrack.hub_roles
    vars:
      youtrack_url: https://youtrack.example.com
      youtrack_api_key: "{{ lookup('ansible.builtin.env', 'YOUTRACK_API_KEY') }}"
      hub_roles:
        - name: Automation Accounts
          copy_from: Agent
          deny:
            - JetBrains.YouTrack.DELETE_ISSUE
```

## Inputs

| Variable | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `youtrack_url` | str | Yes | None | Base URL of the YouTrack server, for example `https://youtrack.example.com`. No trailing slash. |
| `youtrack_api_key` | str | Yes | None | Permanent token with Admin Update App permission. Sent as a bearer token and never printed. |
| `youtrack_validate_certs` | bool | No | `true` | Verify the server certificate. Set to `false` only for a test server with a self-signed certificate. |
| `hub_roles` | list of dict | No | `[]` | Target YouTrack roles to create or synchronize from source roles. |
| `hub_roles_hub_url` | str | No | `"{{ youtrack_url }}/api"` | YouTrack REST API base URL. The variable name is retained for compatibility. |

Each entry of `hub_roles` has:

- `name` (str, required): exact name of the target YouTrack role to create or synchronize.
- `copy_from` (str, required): exact name of the source YouTrack role whose permissions are copied.
- `deny` (list of str, required): exact permission IDs or names to exclude from the target role.

## Behavior

- Reads YouTrack roles in pages of 100, then finds the source and target by their exact names.
- Stops clearly if the source role is missing or ambiguous, or if multiple target roles share the declared name.
- Creates the target role when missing and sets its permissions in the create request.
- Copies the source role's permissions except those whose name or ID exactly matches a value in `deny`.
- Replaces the existing target permission set only when it differs from the desired set. A second run with no intervening
  changes makes no writes and reports no change.
- Fails before writing if source and target resolve to the same role. Permission writes use only the target role ID.
- In check mode, reads the role list and source role, then reports whether it would create or synchronize the target.

Role reads and writes use the YouTrack [roles resource](https://www.jetbrains.com/help/youtrack/devportal/resource-api-roles.html)
and [specific role operations](https://www.jetbrains.com/help/youtrack/devportal/operations-api-roles.html). The YouTrack API
recommends access-management operations for YouTrack integrations; see [Users, Groups, and Access Management](https://www.jetbrains.com/help/youtrack/devportal/api-users-yt-vs-hub.html).
