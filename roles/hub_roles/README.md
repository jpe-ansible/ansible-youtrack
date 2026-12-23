# hub_roles

Creates dedicated YouTrack roles from existing YouTrack roles and synchronizes their permissions. A target receives every
permission held by its source role except permissions matched by `deny`, and the permissions listed in `add`. The role
writes only to the target role named by `name`; it never changes the source role named by `copy_from`.

This role uses the YouTrack REST API access-management endpoints, available in YouTrack 2026.1 and later. Create a
permanent token with YouTrack service scope for a user with Admin Update App permission.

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
| `youtrack_api_key` | str | Yes | None | Permanent token with YouTrack scope; its user needs Admin Update App permission. Sent as bearer, never logged. |
| `youtrack_validate_certs` | bool | No | `true` | Verify the server certificate. Set to `false` only for a test server with a self-signed certificate. |
| `hub_roles` | list of dict | No | `[]` | Target YouTrack roles to create or synchronize from source roles. |

Each entry of `hub_roles` has:

- `name` (str, required): exact name of the target YouTrack role to create or synchronize.
- `copy_from` (str, required): exact name of the source YouTrack role whose permissions are copied.
- `deny` (list of str, required): exact permission keys to exclude from the target role. Exact permission IDs and names
  returned by YouTrack also match; permission keys are preferred.
- `add` (list of str, optional): exact permission keys to grant besides the copied ones. List every permission these keys
  imply too, or each run reports a change.

## Behavior

- Reads YouTrack roles in pages of 100, then finds the source and target by their exact names.
- Stops clearly if the source role is missing or ambiguous, or if multiple target roles share the declared name.
- Creates the target role when missing and sets its permissions in the create request.
- Copies the source role's permissions except those whose key, ID, or name exactly matches a value in `deny`. Permission
  objects are sent to YouTrack by key.
- Compares stored permissions over the kept source keys, ignoring other permissions YouTrack may imply. Before writing, it
  removes any already stored permission matched by `deny`.
- Reads each created or synchronized role back, checks the requested permission keys were stored, and fails with the
  denied permission keys if any remain.
- A second run with no intervening changes makes no writes and reports no change.
- Fails before writing if source and target resolve to the same role. Permission writes use only the target role ID.
- In check mode, reads the role list and source role, then reports whether it would create or synchronize the target.

Role reads and writes use the YouTrack [roles resource](https://www.jetbrains.com/help/youtrack/devportal/resource-api-roles.html)
and [specific role operations](https://www.jetbrains.com/help/youtrack/devportal/operations-api-roles.html).
The YouTrack API recommends access-management operations for YouTrack integrations; see
[Users, Groups, and Access Management](https://www.jetbrains.com/help/youtrack/devportal/api-users-yt-vs-hub.html).
