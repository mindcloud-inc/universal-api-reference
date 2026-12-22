# <img src="https://images.mindcloud.co/apps/icons/sentry-io_1778189457022.png" alt="Sentry IO logo" width="28" height="28"> Sentry IO: Universal API

Monitor Sentry organizations, projects, issues, events, teams, releases, replays, and Explore data from MindCloud workflows and Cirra.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sentryIO/latest
- **Actions:** 22
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://sentry.io
- **Vendor API docs:** https://docs.sentry.io/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Your Organizations](actions/list-your-organizations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sentryIO/actions/list-your-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (22)

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Issue Events](actions/list-issue-events.md) | read | Retrieves events for an issue in Sentry IO. |
| [List Project Error Events](actions/list-project-error-events.md) | read | Retrieves error events from a Sentry IO project. |
| [Resolve Event ID](actions/resolve-event-id.md) | read | Resolves a Sentry IO event ID to event details. |
| [Retrieve Issue Event](actions/retrieve-issue-event.md) | read | Retrieves an event from a Sentry IO issue. |

### Explore Event Query

| Action | Operation | Description |
| --- | --- | --- |
| [Query Explore Events](actions/query-explore-events.md) | read | Queries table-format explore events in Sentry IO. |

### Issue

| Action | Operation | Description |
| --- | --- | --- |
| [List Organization Issues](actions/list-organization-issues.md) | read | Retrieves issues from a Sentry IO organization. |
| [Resolve Short ID](actions/resolve-short-id.md) | read | Retrieves Sentry IO issue details by short ID. |
| [Retrieve Issue](actions/retrieve-issue.md) | read | Retrieves an issue from Sentry IO. |
| [Update Issue](actions/update-issue.md) | update | Updates an existing issue in Sentry IO. |

### Member

| Action | Operation | Description |
| --- | --- | --- |
| [List Organization Members](actions/list-organization-members.md) | read | Retrieves members from a Sentry IO organization. |
| [List Team Members](actions/list-team-members.md) | read | Retrieves members from a Sentry IO team. |
| [Retrieve Organization Member](actions/retrieve-organization-member.md) | read | Retrieves an organization member from Sentry IO. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [List Your Organizations](actions/list-your-organizations.md) | read | Retrieves your organizations from Sentry IO. |
| [Retrieve Organization](actions/retrieve-organization.md) | read | Retrieves an organization from Sentry IO. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [List Organization Projects](actions/list-organization-projects.md) | read | Retrieves projects from a Sentry IO organization. |
| [Retrieve Project](actions/retrieve-project.md) | read | Retrieves a project from Sentry IO. |

### Project Event Count

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Project Event Counts](actions/retrieve-project-event-counts.md) | read | Retrieves project event counts from Sentry IO. |

### Release

| Action | Operation | Description |
| --- | --- | --- |
| [List Organization Releases](actions/list-organization-releases.md) | read | Retrieves releases from a Sentry IO organization. |
| [Retrieve Organization Release](actions/retrieve-organization-release.md) | read | Retrieves an organization release from Sentry IO. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [List Organization Teams](actions/list-organization-teams.md) | read | Retrieves teams from a Sentry IO organization. |
| [Retrieve Team](actions/retrieve-team.md) | read | Retrieves a team from Sentry IO. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Users](actions/list-project-users.md) | read | Retrieves users from a Sentry IO project. |

