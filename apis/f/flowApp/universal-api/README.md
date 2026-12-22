# <img src="https://images.mindcloud.co/apps/icons/flow-app_1774905531973.png" alt="Flow App logo" width="28" height="28"> Flow App: Universal API

Webinar platform for managing Flow events, registrants, operators, surveys, and event reports via the official Flow REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/flowApp/latest
- **Category:** Marketing / Events & Webinars
- **Actions:** 12
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.flowapp.com
- **Vendor API docs:** https://support.flowapp.com/support/solutions/articles/12000076814-flow-api-0-0-4

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Operators](actions/list-operators.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flowApp/actions/list-operators/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (12)

### Event Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Attendee Chat CSV](actions/get-attendee-chat-csv.md) | read |  |
| [Get Event Summary CSV](actions/get-event-summary-csv.md) | read |  |
| [Get Operator Chat CSV](actions/get-operator-chat-csv.md) | read |  |
| [Get Registrants CSV](actions/get-registrants-csv.md) | read |  |

### Event Session

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event](actions/create-event.md) | create |  |
| [Get Event](actions/get-event.md) | read |  |
| [List Events](actions/list-events.md) | read |  |

### Operator

| Action | Operation | Description |
| --- | --- | --- |
| [List Operators](actions/list-operators.md) | read |  |

### Registrant

| Action | Operation | Description |
| --- | --- | --- |
| [Create Registrant](actions/create-registrant.md) | create |  |
| [List Registrants](actions/list-registrants.md) | read |  |

### Survey

| Action | Operation | Description |
| --- | --- | --- |
| [List Event Surveys](actions/list-event-surveys.md) | read |  |

### Survey Response Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Survey Responses CSV](actions/get-survey-responses-csv.md) | read |  |

