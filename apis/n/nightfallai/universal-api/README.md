# <img src="https://images.mindcloud.co/apps/icons/favicon-help-nightfall-ai-48x48_1775763090190.png" alt="Nightfall.ai logo" width="28" height="28"> Nightfall.ai: Universal API

Scan content, manage violations, and review Nightfall security events

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/nightfallai/latest
- **Category:** IT Operations / Security & Compliance
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.nightfall.ai
- **Vendor API docs:** https://help.nightfall.ai/developer-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Violations](actions/list-violations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nightfallai/actions/list-violations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (30)

### Actor Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Get Exfiltration Actor Activity](actions/get-exfiltration-actor-activity.md) | read | Retrieves activity for an exfiltration actor from Nightfall.ai. |
| [Get Posture Actor Activity](actions/get-posture-actor-activity.md) | read | Retrieves activity for a posture actor from Nightfall.ai. |

### Annotation

| Action | Operation | Description |
| --- | --- | --- |
| [Annotate Finding](actions/annotate-finding.md) | update | Updates a finding annotation in Nightfall.ai. |
| [Get Annotation](actions/get-annotation.md) | read | Retrieves an annotation from Nightfall.ai. |
| [Remove Finding Annotation](actions/remove-finding-annotation.md) | delete | Deletes a finding annotation from Nightfall.ai. |

### Asset Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Get Exfiltration Asset Activity](actions/get-exfiltration-asset-activity.md) | read | Retrieves activity for an exfiltration asset from Nightfall.ai. |
| [Get Posture Asset Activity](actions/get-posture-asset-activity.md) | read | Retrieves activity for a posture asset from Nightfall.ai. |

### Device

| Action | Operation | Description |
| --- | --- | --- |
| [List Endpoint Devices](actions/list-endpoint-devices.md) | read | Retrieves endpoint devices from Nightfall.ai. |

### Exfiltration Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Get Exfiltration Event Activity](actions/get-exfiltration-event-activity.md) | read | Retrieves activity for an exfiltration event from Nightfall.ai. |

### Exfiltration Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Exfiltration Event](actions/get-exfiltration-event.md) | read | Retrieves an exfiltration event from Nightfall.ai. |
| [List Exfiltration Events](actions/list-exfiltration-events.md) | read | Retrieves exfiltration events from Nightfall.ai. |
| [Search Exfiltration Events](actions/search-exfiltration-events.md) | read | Finds exfiltration events in Nightfall.ai by filters. |

### File Scan Job

| Action | Operation | Description |
| --- | --- | --- |
| [Scan Uploaded File](actions/scan-uploaded-file.md) | create | Scans an uploaded file with Nightfall.ai. |

### File Upload

| Action | Operation | Description |
| --- | --- | --- |
| [Create File Upload](actions/create-file-upload.md) | create | Creates a file upload in Nightfall.ai. |
| [Finish File Upload](actions/finish-file-upload.md) | update | Finishes a file upload in Nightfall.ai. |
| [Upload File Chunk](actions/upload-file-chunk.md) | update | Uploads a file chunk to Nightfall.ai. |

### Finding

| Action | Operation | Description |
| --- | --- | --- |
| [Get Violation Findings](actions/get-violation-findings.md) | read | Retrieves findings for a violation from Nightfall.ai. |

### Policy Scope

| Action | Operation | Description |
| --- | --- | --- |
| [Update Policy Domain Scope](actions/update-policy-domain-scope.md) | update | Updates a policy domain scope in Nightfall.ai. |
| [Update Policy User Scope](actions/update-policy-user-scope.md) | update | Updates a policy user scope in Nightfall.ai. |

### Posture Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Get Posture Event Activity](actions/get-posture-event-activity.md) | read | Retrieves activity for a posture event from Nightfall.ai. |

### Posture Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Posture Event](actions/get-posture-event.md) | read | Retrieves a posture event from Nightfall.ai. |
| [List Posture Events](actions/list-posture-events.md) | read | Retrieves posture events from Nightfall.ai. |
| [Search Posture Events](actions/search-posture-events.md) | read | Finds posture events in Nightfall.ai by filters. |

### Repository

| Action | Operation | Description |
| --- | --- | --- |
| [List GitHub Repositories](actions/list-git-hub-repositories.md) | read | Retrieves GitHub repositories from Nightfall.ai. |

### Scan Result

| Action | Operation | Description |
| --- | --- | --- |
| [Scan Text](actions/scan-text.md) | create | Scans text for sensitive data with Nightfall.ai. |

### Violation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Violation](actions/get-violation.md) | read | Retrieves a violation from Nightfall.ai. |
| [List Violations](actions/list-violations.md) | read | Retrieves violations from Nightfall.ai. |
| [Search Violations](actions/search-violations.md) | read | Finds violations in Nightfall.ai by search filters. |
| [Take Action on Violations](actions/take-action-on-violations.md) | update | Updates violations by applying actions in Nightfall.ai. |

### Violation Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Get Violation Activity](actions/get-violation-activity.md) | read | Retrieves activity for a violation from Nightfall.ai. |

