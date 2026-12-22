# <img src="https://images.mindcloud.co/apps/icons/image-2840-vectorized_1777471197999.png" alt="PostHog logo" width="28" height="28"> PostHog: Universal API

Analyze product usage, replay sessions, run experiments, and capture events.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/postHog/latest
- **Category:** Business Intelligence / Analytics & BI
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://posthog.com/
- **Vendor API docs:** https://posthog.com/docs/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Organizations](actions/list-organizations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/postHog/actions/list-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (8)

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [List Activity Log](actions/list-activity-log.md) | read | Retrieves activity log entries from a PostHog project. |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [List Organizations](actions/list-organizations.md) | read | Retrieves organizations from PostHog. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [List Persons](actions/list-persons.md) | read | Retrieves persons from a PostHog project. |

### Organization Invite

| Action | Operation | Description |
| --- | --- | --- |
| [Add or Invite Members](actions/add-or-invite-members.md) | create | Creates an organization invite in PostHog. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from a PostHog organization. |

### Query

| Action | Operation | Description |
| --- | --- | --- |
| [Query](actions/query.md) | read | Retrieves query results from a PostHog project. |

### Recordings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Session Recording](actions/get-session-recording.md) | read | Retrieves a session recording from a PostHog project. |
| [List Session Recordings](actions/list-session-recordings.md) | read | Retrieves session recordings from a PostHog project. |

