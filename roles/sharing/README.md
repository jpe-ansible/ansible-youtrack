# sharing

Shares existing YouTrack tags and saved searches with named users.

## Usage

```yaml
roles:
  - role: jpe_ansible.youtrack.sharing
    vars:
      youtrack_url: https://youtrack.example.com
      youtrack_api_key: "{{ lookup('ansible.builtin.env', 'YOUTRACK_API_KEY') }}"
      sharing_declared:
        - user: example-agent
          tags: [Urgent]
          saved_searches: [My open issues]
```

## Inputs

| Variable | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `youtrack_url` | str | Yes | None | Base URL of the YouTrack server, for example `https://youtrack.example.com`. No trailing slash. |
| `youtrack_api_key` | str | Yes | None | Permanent token of a user who can update the declared tags and saved searches. Never printed. |
| `youtrack_validate_certs` | bool | No | `true` | Verify the server certificate. Set to `false` only for a test server with a self-signed certificate. |
| `sharing_declared` | list of dict | No | `[]` | Users and what is shared with each one. |

Each entry of `sharing_declared` has:

- `user` (str, required): the login of an existing YouTrack user.
- `tags` (list of str, optional): tags that the user may see and add to issues.
- `saved_searches` (list of str, optional): saved searches that the user may see.

## Behavior

- Adds the user to the sharing settings and keeps every user and group that already has access.
- Shares every tag or saved search that has a declared name, because two users can own one with the same name.
- Updates only what the token may update. Run the role once per owner when several accounts own the tags or searches.
- Never gives the right to change or delete a tag or saved search.
- Stops when a declared name does not exist or is hidden from the token.
- Reads back each change, and stops when the stored users or groups differ from what was expected.
- In check mode, reports each tag and saved search it would share, with its owner, and makes no write request.
