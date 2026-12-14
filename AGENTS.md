# AI Agents Configuration

Ansible collection `jpe_ansible.youtrack` declares YouTrack enum, state, version, build, owned and user bundles, global custom fields and issue link
types as code.

## Rules

- Do not add `.py`, `.sh`, or `.rb` files; roles have no `files/` directories.
- Use generic examples only: `https://youtrack.example.com` and the project short name `DEMO`.
- Every task that sends the API key sets `no_log: true`.
- No role removes a bundle, value, field or link type. The `custom_fields` role detaches a project attachment only when
  its project is listed in `detach_from`; detaching drops that field's stored values in the project.
