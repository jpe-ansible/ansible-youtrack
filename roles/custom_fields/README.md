# custom_fields

Creates global custom fields in YouTrack and attaches them to projects. It sets the empty-value setting and default
values on each bundle-backed attachment when they differ from the declaration.

## Usage

```yaml
roles:
  - role: jpe_ansible.youtrack.custom_fields
    vars:
      youtrack_url: https://youtrack.example.com
      youtrack_api_key: "{{ lookup('ansible.builtin.env', 'YOUTRACK_API_KEY') }}"
      custom_fields_declared:
        - name: Type
          field_type: enum[1]
          bundle: Types
          default_values: [Bug]
          projects:
            - DEMO
          can_be_empty: false
        - name: Due Date
          field_type: date
          projects:
            - DEMO
```

### Project overrides

A project in `project_overrides` can take its own bundle, empty-value setting, or default values. The field-level
`bundle` is still the default bundle of a new field.

```yaml
custom_fields_declared:
  - name: Type
    field_type: enum[1]
    bundle: Types
    default_values: [Bug]
    projects:
      - DEMO
    project_overrides:
      - project: SAMPLE
        bundle: Kinds
        can_be_empty: false
        default_values: [Feature]
```

The field attaches to `DEMO` with the bundle `Types` and `Bug` as its default value. It attaches to `SAMPLE` with the
bundle `Kinds`, `Feature` as its default value, and an empty-value setting of false.

### Detaching a project attachment

List project short names in `detach_from` to detach the field from those projects:

```yaml
custom_fields_declared:
  - name: Type
    field_type: enum[1]
    bundle: Types
    detach_from: [DEMO]
```

Before detaching, the role checks whether any issue in that project has a value for the field. It stops if it finds one
unless `detach_with_values: true` is set. Detaching drops the field's stored values in that project. It leaves the global
custom field in YouTrack.

## Inputs

| Variable | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `youtrack_url` | str | Yes | None | Base URL of the YouTrack server, for example `https://youtrack.example.com`. No trailing slash. |
| `youtrack_api_key` | str | Yes | None | Permanent token of a user who can administer fields and projects. Sent as a bearer token and never printed. |
| `youtrack_validate_certs` | bool | No | `true` | Verify the server certificate. Set to `false` only for a test server with a self-signed certificate. |
| `custom_fields_declared` | list of dict | No | `[]` | Global custom fields to ensure. |

Each entry of `custom_fields_declared` has:

- `name` (str, required): the field name. The field is matched by this name.
- `field_type` (str, required): one of `string`, `text`, `integer`, `float`, `date`, `date and time`, `period`,
  `enum[1]`, `enum[*]`, `state[1]`, `version[1]`, `version[*]`, `build[1]`, `build[*]`, `ownedField[1]`, `ownedField[*]`,
  `user[1]` or `user[*]`.
- `bundle` (str, optional): the name of an existing bundle of the field's kind. Required for every bundle-backed type
  (see the table below). The role fails when it is missing. It is the default bundle of a new field, and each
  attachment must use it.
- `projects` (list of str, optional): short names of the projects the field is attached to. Default `[]`.
- `detach_from` (list of str, optional): short names of projects from which to detach the field. Default `[]`. A
  project cannot also appear in `projects` or `project_overrides`.
- `detach_with_values` (bool, optional): allow detachment when issues in the project have values for the field. Default
  `false`. Detaching drops those stored values.
- `auto_attach` (bool, optional): whether YouTrack adds the field to each new project created from the Default template.
  It does not change existing projects; name them in `projects`. If omitted, the current setting stays as it is.
- `can_be_empty` (bool, optional): whether an issue in each attached project may leave the field empty. Default `true`.
  Only bundle-backed types take `false`. The other types have no empty-value setting. A workflow rule can make a field
  of another type required.
- `default_values` (list of str, optional): names of the values that are defaults in each attached project. Only
  bundle-backed types take this setting. A project override can set its own list; if neither level specifies a list,
  that project's defaults stay unchanged.
- `project_overrides` (list of dict, optional): projects that take their own bundle, empty-value setting, default
  values, or a combination. Default `[]`.
  Each entry has:
  - `project` (str, required): the short name of the project. Each project appears once in the list.
  - `bundle` (str, optional): the name of an existing bundle of the field's kind. Only bundle-backed types take a bundle.
  - `can_be_empty` (bool, optional): whether an issue in this project may leave the field empty. Only bundle-backed
    types take `false`.
  - `default_values` (list of str, optional): names of the values that are defaults in this project. Only
    bundle-backed types take this setting. If omitted, the field-level list is used when provided.

  A project named in `project_overrides` is attached like a project in `projects`. If a project appears in both lists,
  its entry wins. A key that an entry omits falls back to the corresponding field-level setting.

### Bundle-backed types

A bundle-backed type takes a bundle of its own kind. The role reads the bundles of a kind only when a declared field
uses that kind.

| Field type | Bundle kind | Bundle `$type` | Project attachment `$type` |
| --- | --- | --- | --- |
| `enum[1]`, `enum[*]` | enum | `EnumBundle` | `EnumProjectCustomField` |
| `state[1]` | state | `StateBundle` | `StateProjectCustomField` |
| `version[1]`, `version[*]` | version | `VersionBundle` | `VersionProjectCustomField` |
| `build[1]`, `build[*]` | build | `BuildBundle` | `BuildProjectCustomField` |
| `ownedField[1]`, `ownedField[*]` | owned | `OwnedBundle` | `OwnedProjectCustomField` |
| `user[1]`, `user[*]` | user | `UserBundle` | `UserProjectCustomField` |

## Behavior

- Creates a missing field. For a bundle-backed type, the named bundle becomes the field's default bundle.
- Sets auto-attach when `auto_attach` is declared and differs from the current setting.
- Fails when a field with the same name exists with another type. The role never changes the type of a field.
- Fails when a named bundle does not exist. Check mode reports this instead of failing.
- Fails when a named project does not exist.
- Attaches the field to each named project that has no attachment yet. The attach request of a project in
  `project_overrides` names that entry's bundle, sends empty default values and allows empty values, so the server
  copies no default values from the field default bundle into the new attachment.
- Fails when an existing attachment uses another bundle than the one declared for its project. The role does not change
  the bundle of an attachment.
- Sets `canBeEmpty` on a bundle-backed attachment when it differs from the setting declared for its project.
- Sets project default values when the declared list differs from the project's current list. A project override list
  wins; if omitted there, the field-level list is used. If omitted at both levels, the project's defaults stay as they
  are. Each name must exist in that project's bundle.
- Fails before reading or changing fields when `default_values` is declared for a field type without a bundle.
- Fails when a field of another type declares `can_be_empty: false`, in the field or in a project override.
- Fails before it writes the field when a project override names a bundle for a field type without one, declares
  `can_be_empty: false` for a field type without an empty-value setting, names a project twice, or names a bundle that
  does not exist.
- Fails before any write when a project appears in both `projects` or `project_overrides` and `detach_from`.
- Checks for issue values before detaching. If any issue has a value, it stops unless `detach_with_values: true` is set.
- Detaches only the project attachment named in `detach_from`; the global field remains. Detaching drops that field's
  stored values in the project.
- In check mode, reports each field, attachment and update it would change, and makes no write request.
- In check mode, reports each requested project detachment without deleting the attachment.

## Known limits

- In check mode, a bundle that does not exist yet cannot be confirmed as the default bundle of a field. The run says so.
- In check mode, the empty-value setting of a new attachment is not predicted. The run sets it after the attach request
  when it differs.
- In check mode, default values for a new attachment are reported as planned without attempting an API write.
