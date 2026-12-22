# <img src="https://images.mindcloud.co/apps/icons/vistaly_1775763654100.png" alt="Vistaly logo" width="28" height="28"> Vistaly: Universal API

Manage product cards, feedback, and metrics in Vistaly

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/vistaly/latest
- **Category:** Productivity / Project Management
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://vistaly.com
- **Vendor API docs:** https://docs.vistaly.com/api-reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Auth Info](actions/get-auth-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vistaly/actions/get-auth-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (15)

### Auth Info

| Action | Operation | Description |
| --- | --- | --- |
| [Get Auth Info](actions/get-auth-info.md) | read | Retrieves auth info from Vistaly. |

### Card

| Action | Operation | Description |
| --- | --- | --- |
| [Create Card](actions/create-card.md) | create | Creates a new card in Vistaly. |
| [Get Card Context](actions/get-card-context.md) | read | Retrieves card context from Vistaly. |
| [Get Card Details](actions/get-card-details.md) | read | Retrieves card details from Vistaly. |
| [Search Cards](actions/search-cards.md) | read | Finds cards in Vistaly by semantic search. |
| [Update Card](actions/update-card.md) | update | Updates an existing card in Vistaly. |
| [Update Card Parents](actions/update-card-parents.md) | update | Updates a card's parents in Vistaly. |

### Card Metric

| Action | Operation | Description |
| --- | --- | --- |
| [Submit Bulk Metrics for Card](actions/submit-bulk-metrics-for-card.md) | create | Creates bulk metrics for a card in Vistaly. |
| [Submit Metrics for Card](actions/submit-metrics-for-card.md) | create | Creates metrics for a card in Vistaly. |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [List Card Comments](actions/list-card-comments.md) | read | Retrieves comments for a card from Vistaly. |

### Feedback

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Feedback](actions/delete-feedback.md) | delete | Deletes existing feedback from Vistaly. |
| [Submit User Feedback](actions/submit-user-feedback.md) | create | Creates user feedback in Vistaly. |

### Health

| Action | Operation | Description |
| --- | --- | --- |
| [Health Check](actions/health-check.md) | read | Retrieves health status from Vistaly. |

### Interview

| Action | Operation | Description |
| --- | --- | --- |
| [Get Interview Transcript](actions/get-interview-transcript.md) | read | Retrieves an interview transcript from Vistaly. |
| [Submit Interview Data](actions/submit-interview-data.md) | create | Creates interview data in Vistaly. |

