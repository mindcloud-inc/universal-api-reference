# <img src="https://images.mindcloud.co/apps/icons/launch-darkly_1774459818715.png" alt="LaunchDarkly logo" width="28" height="28"> LaunchDarkly: Universal API

Manage LaunchDarkly flags, contexts, segments, and environments

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/launchDarkly/latest
- **Category:** IT Operations / DevOps
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://launchdarkly.com
- **Vendor API docs:** https://launchdarkly.com/docs/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/launchDarkly/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Auditlogentry

| Action | Operation | Description |
| --- | --- | --- |
| [List Audit Log](actions/list-audit-log.md) | read | Retrieves audit log entries from LaunchDarkly. |

### Context

| Action | Operation | Description |
| --- | --- | --- |
| [Get Context](actions/get-context.md) | read | Retrieves a context from LaunchDarkly by kind and key. |
| [Search Contexts](actions/search-contexts.md) | read | Finds contexts in LaunchDarkly by search criteria. |

### Environment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Environment](actions/get-environment.md) | read | Retrieves an environment from LaunchDarkly. |
| [List Environments](actions/list-environments.md) | read | Retrieves environments from LaunchDarkly. |
| [Update Environment](actions/update-environment.md) | update | Updates an existing environment in LaunchDarkly. |

### Featureflag

| Action | Operation | Description |
| --- | --- | --- |
| [Copy Feature Flag](actions/copy-feature-flag.md) | create | Copies feature flag settings between LaunchDarkly environments. |
| [Create Feature Flag](actions/create-feature-flag.md) | create | Creates a new feature flag in LaunchDarkly. |
| [Delete Feature Flag](actions/delete-feature-flag.md) | delete | Deletes an existing feature flag from LaunchDarkly. |
| [Get Feature Flag](actions/get-feature-flag.md) | read | Retrieves a feature flag from LaunchDarkly. |
| [List Feature Flags](actions/list-feature-flags.md) | read | Retrieves feature flags from LaunchDarkly. |
| [Update Feature Flag](actions/update-feature-flag.md) | update | Updates an existing feature flag in LaunchDarkly. |

### Flagevaluation

| Action | Operation | Description |
| --- | --- | --- |
| [Evaluate Flags](actions/evaluate-flags.md) | read | Evaluates feature flags for a LaunchDarkly context. |

### Flagstatus

| Action | Operation | Description |
| --- | --- | --- |
| [Get Environment Flag Status](actions/get-environment-flag-status.md) | read | Retrieves a feature flag status for one LaunchDarkly environment. |
| [Get Flag Status](actions/get-flag-status.md) | read | Retrieves a feature flag status across LaunchDarkly environments. |
| [List Flag Statuses](actions/list-flag-statuses.md) | read | Retrieves feature flag statuses from LaunchDarkly. |

### Member

| Action | Operation | Description |
| --- | --- | --- |
| [List Members](actions/list-members.md) | read | Retrieves account members from LaunchDarkly. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves a project from LaunchDarkly. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from LaunchDarkly. |

### Segment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Segment](actions/create-segment.md) | create | Creates a new segment in LaunchDarkly. |
| [Delete Segment](actions/delete-segment.md) | delete | Deletes an existing segment from LaunchDarkly. |
| [Get Segment](actions/get-segment.md) | read | Retrieves a segment from LaunchDarkly. |
| [List Segments](actions/list-segments.md) | read | Retrieves segments from LaunchDarkly. |
| [Update Segment](actions/update-segment.md) | update | Updates an existing segment in LaunchDarkly. |

