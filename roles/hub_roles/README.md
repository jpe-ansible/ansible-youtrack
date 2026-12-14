# hub_roles

Creates dedicated YouTrack Hub roles from existing roles and synchronizes their permissions. A target receives every
permission held by its source role except permissions named in `deny`. Existing target permissions outside that set are
removed. The role writes only to the target role named by `name`; it never changes the source role named by `copy_from`.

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
            - Delete Issue
```

## Inputs

| Variable | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `youtrack_url` | str | Yes | None | Base URL of the YouTrack server, for example `https://youtrack.example.com`. No trailing slash. |
| `youtrack_api_key` | str | Yes | None | Permanent token for a Hub administrator with role management permissions. Sent as a bearer token and never printed. |
| `youtrack_validate_certs` | bool | No | `true` | Verify the server certificate. Set to `false` only for a test server with a self-signed certificate. |
| `hub_roles` | list of dict | No | `[]` | Target roles to create or synchronize from source roles. |
| `hub_roles_hub_url` | str | No | `"{{ youtrack_url }}/hub/api/rest"` | Hub REST API base URL. |

Each entry of `hub_roles` has:

- `name` (str, required): exact name of the target Hub role to create or synchronize.
- `copy_from` (str, required): exact name of the source Hub role whose permissions are copied.
- `deny` (list of str, required): exact permission keys or names to exclude from the target role.

## Behavior

- Finds exactly one source Hub role by its exact name and stops clearly if it is missing or ambiguous.
- Finds the target by its exact name and creates it when it is missing. The created key is the target name lowercased
  with spaces replaced by hyphens.
- Copies the source role's permissions except those whose name or key exactly matches a value in `deny`.
- Adds missing desired permissions and removes target permissions outside the desired set. A second run with no
  intervening changes makes no writes and reports no change.
- Fails before writing if source and target resolve to the same role. Permission writes use only the target role ID.
- In check mode, reads both roles and reports whether it would create or synchronize the target without sending writes.

All role reads and writes use the Hub [roles resource](https://www.jetbrains.com/help/hub/hub-rest-api-roles.html).
Permission reconciliation uses its [role permissions resource](https://www.jetbrains.com/help/hub/hub-rest-api-roles-permissions-of-role.html),
including the [add permission](https://www.jetbrains.com/help/hub/hub-rest-api-roles-permissions-of-role-add-permission-to-permissions-of-a-role.html)
and [remove permission](https://www.jetbrains.com/help/hub/hub-rest-api-roles-permissions-of-role-remove-permission-from-permissions-of-a-role.html)
operations.
