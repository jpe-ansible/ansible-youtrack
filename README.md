# ansible-youtrack

[![CI][ci-badge]][ci-runs] [![Release][release-badge]][releases] [![License][license-badge]][license]

[ci-badge]: https://github.com/jpe-ansible/ansible-youtrack/actions/workflows/ci-gate.yml/badge.svg?branch=main
[ci-runs]: https://github.com/jpe-ansible/ansible-youtrack/actions/workflows/ci-gate.yml?query=branch%3Amain
[release-badge]: https://img.shields.io/github/v/release/jpe-ansible/ansible-youtrack?sort=semver
[releases]: https://github.com/jpe-ansible/ansible-youtrack/releases
[license-badge]: https://img.shields.io/github/license/jpe-ansible/ansible-youtrack
[license]: LICENSE

Ansible collection `jpe_ansible.youtrack`. Its roles make a JetBrains YouTrack configuration match a declared
configuration. They manage projects, enum, state, version, build, owned and user bundles, global custom fields, issue
link types, YouTrack roles, service users and their roles, YouTrack group project role assignments, and named Hub permanent
tokens for service users. One role, `export`, reads a server's configuration into a local JSON file and changes nothing
on the server.

## Installation

Build the collection from this repository and install the tarball:

```sh
ansible-galaxy collection build --output-path ./build --force
ansible-galaxy collection install ./build/jpe_ansible-youtrack-*.tar.gz
```

The collection requires Ansible 2.17 or later. It has no collection dependencies.

## Usage

1. Create a permanent token for a YouTrack user who can administer projects, bundles, custom fields and link types.
2. Export the token. Do not write it into a file.

   ```sh
   export YOUTRACK_API_KEY=<token>
   ```

3. Run a check run first. It reads the server and writes nothing.

   ```sh
   ansible-playbook -i localhost, examples/site.yml --check
   ```

4. Run again without `--check`. Then run it a second time. The second run changes nothing.

The `hub_roles` role requires a permanent token with YouTrack service scope for a user with Admin Update App permission.

The example playbook is in [`examples/site.yml`](examples/site.yml). Its declarations are in
[`examples/vars/youtrack.yml`](examples/vars/youtrack.yml). A minimal play looks like this:

```yaml
- name: Match the YouTrack configuration
  hosts: localhost
  gather_facts: false
  vars:
    youtrack_url: https://youtrack.example.com
    youtrack_api_key: "{{ lookup('ansible.builtin.env', 'YOUTRACK_API_KEY') }}"
    bundles_enum:
      - name: Types
        values:
          - name: Bug
  roles:
    - jpe_ansible.youtrack.bundles
```

Run the bundles role before the custom fields role. A bundle-backed field (enum, state, version, build, ownedField or
user) uses a bundle, so the bundle must exist.

## Roles

| Role | Manages | Reference |
| --- | --- | --- |
| `jpe_ansible.youtrack.projects` | Projects and their names, leaders, descriptions and archived state. | [README](roles/projects/README.md) |
| `jpe_ansible.youtrack.bundles` | Enum, state, version, build, owned and user bundles and their values. | [README](roles/bundles/README.md) |
| `jpe_ansible.youtrack.custom_fields` | Global fields, project attachments, defaults and explicit detachment. | [README](roles/custom_fields/README.md) |
| `jpe_ansible.youtrack.link_types` | Issue link types and their labels and flags. | [README](roles/link_types/README.md) |
| `jpe_ansible.youtrack.hub_roles` | Dedicated YouTrack roles copied from source roles with denied permissions. | [README](roles/hub_roles/README.md) |
| `jpe_ansible.youtrack.service_users` | Named Hub service users and their global or project roles. | [README](roles/service_users/README.md) |
| `jpe_ansible.youtrack.group_project_roles` | Project-scoped YouTrack roles for named YouTrack groups. | [README](roles/group_project_roles/README.md) |
| `jpe_ansible.youtrack.service_tokens` | Named Hub permanent tokens for existing YouTrack service users. | [README](roles/service_tokens/README.md) |
| `jpe_ansible.youtrack.sharing` | Access of named users to existing tags and saved searches. | [README](roles/sharing/README.md) |
| `jpe_ansible.youtrack.export` | A server's configuration, written to one local JSON file. Changes nothing on the server. | [README](roles/export/README.md) |

## Variable reference

### Connection variables

Every role takes these variables.

| Variable | Required | Default | Description |
| --- | --- | --- | --- |
| `youtrack_url` | Yes | None | Base URL of the YouTrack server, for example `https://youtrack.example.com`. No trailing slash. |
| `youtrack_api_key` | Yes | None | Permanent token of a user with the rights the role needs. Sent as a bearer token and never printed. |
| `youtrack_validate_certs` | No | `true` | Verify the server certificate. Set to `false` only for a test server with a self-signed certificate. |

### Declaration variables

Each role takes the lists shown below. An empty list, the default, changes nothing.

| Variable | Role | Default | Entry fields |
| --- | --- | --- | --- |
| `bundles_enum` | `bundles` | `[]` | `name`, `values` (each value: `name`, `color_id`, `description`) |
| `bundles_state` | `bundles` | `[]` | `name`, `values` (each value: `name`, `is_resolved`, `color_id`, `description`) |
| `bundles_version` | `bundles` | `[]` | `name`, `values` (each value: `name`, `description`, `color_id`, `released`, `archived`, `release_date`) |
| `bundles_build` | `bundles` | `[]` | `name`, `values` (each value: `name`, `description`, `color_id`, `assemble_date`) |
| `bundles_owned` | `bundles` | `[]` | `name`, `values` (each value: `name`, `owner`, `description`, `color_id`) |
| `bundles_user` | `bundles` | `[]` | `name`, `users`, `groups` |
| `projects_declared` | `projects` | `[]` | `short_name`, `name`, `leader`, `description`, `archived` |
| `custom_fields_declared` | `custom_fields` | `[]` | See [the role README](roles/custom_fields/README.md) for the entry fields and their defaults. |
| `link_types_declared` | `link_types` | `[]` | `name`, `source_to_target`, `target_to_source`, `directed`, `aggregation` |
| `hub_roles` | `hub_roles` | `[]` | `name`, `copy_from`, `deny` |
| `service_users_declared` | `service_users` | `[]` | `login`, `full_name`, `roles` (each role: `role`, optional `project`) |
| `group_project_roles_declared` | `group_project_roles` | `[]` | `group`, `role`, `project` |
| `service_tokens_declared` | `service_tokens` | `[]` | `login`, `name` |
| `sharing_declared` | `sharing` | `[]` | `user`, `tags`, `saved_searches` |

The `hub_roles.deny` values match exact YouTrack permission keys; exact permission IDs and names returned by YouTrack
also match. The entry fields, their types and their defaults are in each role's README. The service tokens role accepts
`service_tokens_hub_url`, `service_tokens_hub_service_id`, and
`service_tokens_remint`; see their READMEs.

## Behavior

### Idempotency

Each role reads the current state of its items first, reading every page of each list. It writes only what differs
from the declaration. A run with the same declaration as the last run changes nothing.

The `projects` role resolves each leader login to exactly one YouTrack user before it creates or updates that project.

### Check mode

With `--check`, each role reads the server and makes no write request. The `uri` module does not support check mode,
so each write is skipped by a condition. Each change the role would make is reported as a debug message. The run
counts it as changed.

`--diff` shows nothing for these roles. The `uri` module returns no diff data, so the predicted changes appear as
messages instead.

Check mode cannot confirm the default bundle of a custom field whose bundle does not exist yet. The run reports that
instead of guessing.

### Declared changes

The configuration roles create and update. They never delete a project, bundle, bundle value, custom field or link type,
and they never rename one. The `custom_fields` role detaches a project attachment only when its project is listed in
`detach_from`; detaching drops the field's stored values in that project. The service tokens role deletes a permanent
token only when its name is listed in `service_tokens_remint`. An item that the declaration does not name stays as it is.

The service tokens role returns only newly created values in the `service_tokens_minted` fact, and hides that fact
from task output. The calling play is responsible for storing those values in its secret store. The
`service_tokens_present` fact lists the declared names that exist after the run.

### Refusals

The run stops at the item that fails. Items handled earlier in the same run keep their changes. The run stops in these
cases:

- A custom field exists with another field type. The role never changes a field type.
- A custom field that is not a bundle-backed field declares `can_be_empty: false`. Only bundle-backed fields (enum,
  state, version, build, ownedField and user) have this setting.
- An attachment uses another bundle than the declaration. The role never changes the bundle of an attachment.
- A custom field names a bundle or project that does not exist.
- Two project declarations use the same short name, or a declared project leader login does not match exactly one user.
- A project default value is not in that project's bundle, or `default_values` is declared for a field type without a
  bundle.
- A project appears in both `projects` or `project_overrides` and `detach_from`, or issues have field values and
  `detach_with_values` is not true.
- A bundle declares the same value name twice.
- A list has more entries than the read limit of 10000. The run stops rather than act on a partial list.
- A service user login does not match exactly one Hub user, or more than one token for that user has the declared name.

### Export

The `export` role is outside the rules above. It reads a server and writes one local JSON file. It sends only `GET`
requests and changes nothing on the server. See its [README](roles/export/README.md).

### Errors

An HTTP error stops the run. The message gives the HTTP status and the server's response text, cut to 300 characters.
The API key is never printed. Requests that carry it set `no_log`.

## Testing

Each Molecule scenario runs from the repository root and contacts no YouTrack server.

- `molecule test -s argument_specs` checks each role's argument spec with valid and invalid input.
- `molecule test -s behavior` runs each role against a WireMock stub of the YouTrack REST API. It needs Docker.

## Requirements

- Ansible 2.17 or later.
- The YouTrack REST API as described in the JetBrains
  [REST API reference](https://www.jetbrains.com/help/youtrack/devportal/youtrack-rest-api.html).

## Development

The repository ships a Nix development shell. Run `direnv allow` once. Then run `pre-commit run --all-files` from the
repository root.

## Contributing

Open a pull request against `develop`. Keep each commit to one change. A role creates and updates only; it never
deletes or renames an item. Every task that sends the API key sets `no_log: true`. Examples use
`https://youtrack.example.com` and the project short name `DEMO`.

## License

Apache License 2.0. See [LICENSE](LICENSE).

---

Documentation: <https://docs.jacobpevans.com>
