# <img src="https://images.mindcloud.co/apps/icons/satismeter_1773787509905.png" alt="SatisMeter logo" width="28" height="28"> SatisMeter: Universal API

Manage surveys, responses, users, and feedback analytics

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/satisMeter/latest
- **Category:** Support / Customer Success
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://satismeter.com
- **Vendor API docs:** https://app.satismeter.com/apidoc

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Project](actions/get-project.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/satisMeter/actions/get-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "61fce0adea447e24ec27d606"
  }
}'
```

## Actions (13)

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Get Survey](actions/get-survey.md) | read |  |
| [List Surveys](actions/list-surveys.md) | read |  |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Track Event](actions/track-event.md) | create |  |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read |  |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Survey Statistics](actions/get-survey-statistics.md) | read |  |

### Satisfaction Responses

| Action | Operation | Description |
| --- | --- | --- |
| [Insert NPS Survey Response](actions/insert-nps-survey-response.md) | create |  |
| [List Project Responses](actions/list-project-responses.md) | read |  |
| [List Survey Responses](actions/list-survey-responses.md) | read |  |

### Subscribers

| Action | Operation | Description |
| --- | --- | --- |
| [List Unsubscribed Emails](actions/list-unsubscribed-emails.md) | read |  |
| [Update Unsubscribed Emails](actions/update-unsubscribed-emails.md) | update |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Delete User](actions/delete-user.md) | delete |  |
| [List Users](actions/list-users.md) | read |  |
| [Upsert User](actions/upsert-user.md) | update |  |

