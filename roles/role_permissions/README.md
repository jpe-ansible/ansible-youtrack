# role_permissions

Removes listed permissions from named YouTrack Hub roles. The role only removes permissions it is told to remove, and
never deletes roles.

## Usage

```yaml
roles:
  - role: jpe_ansible.youtrack.role_permissions
    vars:
      youtrack_url: https://youtrack.example.com
      youtrack_api_key: "{{ lookup('ansible.builtin.env', 'YOUTRACK_API_KEY') }}"
      youtrack_role_permissions_deny:
        - role: Agent
          permissions:
            - Delete Issue
```

## Inputs

| Variable | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `youtrack_url` | str | Yes | None | Base URL of the YouTrack server, for example `https://youtrack.example.com`. No trailing slash. |
| `youtrack_api_key` | str | Yes | None | Permanent token for a Hub administrator with role management permissions. Sent as a bearer token and never printed. |
| `youtrack_validate_certs` | bool | No | `true` | Verify the server certificate. Set to `false` only for a test server with a self-signed certificate. |
| `youtrack_role_permissions_deny` | list of dict | No | `[]` | Permissions to remove from named roles. |

Each entry of `youtrack_role_permissions_deny` has:

- `role` (str, required): exact name of an existing Hub role.
- `permissions` (list of str, required): exact permission keys or names to remove from the role. For example,
  `Delete Issue`.

## Behavior

- Finds exactly one Hub role by its exact name and stops with a clear error if it is missing or ambiguous.
- Reads all permissions held by that role and removes only listed permissions that match exactly by name or key.
- Leaves unlisted permissions and roles unchanged.
- Stops if a listed permission name or key matches multiple permissions in the role; provide a unique key instead.
- In check mode, reads the Hub and reports permissions it would remove without making a write request.
- Makes no write request on a second run after the listed permissions have been removed.

The API key needs Hub `Manage Role` and `Low-level Admin Read` permissions to edit role permissions. `Manage Role` is
the documented combined permission that replaced the older `Update Role` permission. See JetBrains' documentation for
[editing roles](https://www.jetbrains.com/help/hub/configuring-role-settings.html) and the
[role permissions API](https://www.jetbrains.com/help/hub/hub-rest-api-roles-permissions-of-role-remove-permission-from-permissions-of-a-role.html).
