# <img src="https://images.mindcloud.co/apps/icons/climbo20_1774462422075.png" alt="Climbo 2.0 logo" width="28" height="28"> Climbo 2.0: Universal API

Manage Climbo agency clients, plans, and webhook subscriptions through the public Climbo API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/climbo20/latest
- **Category:** Marketing
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.climbo.com/
- **Vendor API docs:** https://climbo.readme.io/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Plans](actions/list-plans.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/climbo20/actions/list-plans/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (10)

### Client

| Action | Operation | Description |
| --- | --- | --- |
| [Add Client](actions/add-client.md) | create | Creates a new client in Climbo 2.0. |
| [Change Client Plan](actions/change-client-plan.md) | update | Updates a client's plan in Climbo 2.0. |
| [Change Client Status](actions/change-client-status.md) | update | Updates a client's status in Climbo 2.0. |
| [Delete Client](actions/delete-client.md) | delete | Deletes a client from Climbo 2.0. |
| [Get Client](actions/get-client.md) | read | Retrieves a client from Climbo 2.0. |
| [List Clients](actions/list-clients.md) | read | Retrieves agency clients from Climbo 2.0. |

### Plan

| Action | Operation | Description |
| --- | --- | --- |
| [Get Plan](actions/get-plan.md) | read | Retrieves a subscription plan from Climbo 2.0. |
| [List Plans](actions/list-plans.md) | read | Retrieves subscription plans from Climbo 2.0. |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subscription](actions/create-subscription.md) | create | Creates a webhook subscription in Climbo 2.0. |
| [Delete Subscription](actions/delete-subscription.md) | delete | Deletes a webhook subscription from Climbo 2.0. |

