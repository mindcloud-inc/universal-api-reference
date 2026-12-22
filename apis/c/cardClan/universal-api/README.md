# <img src="https://images.mindcloud.co/apps/icons/clip-path-group-1_1781292073214.png" alt="CardClan logo" width="28" height="28"> CardClan: Universal API

Send personalized digital cards and automate card delivery from CardClan workspaces.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cardClan/latest
- **Category:** Marketing
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://cardclan.io/
- **Vendor API docs:** https://docs.cardclan.io/api-reference/integration/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Workspaces](actions/list-workspaces.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cardClan/actions/list-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (11)

### Authentication

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Authentication](actions/validate-authentication.md) | read | Retrieves user details for a valid CardClan integration key. |

### Card

| Action | Operation | Description |
| --- | --- | --- |
| [List Cards](actions/list-cards.md) | read | Retrieves cards from a CardClan workspace. |

### Carddelivery

| Action | Operation | Description |
| --- | --- | --- |
| [Send Card](actions/send-card.md) | create | Sends a personalized CardClan card by email. |

### Carddetail

| Action | Operation | Description |
| --- | --- | --- |
| [Get Card Details](actions/get-card-details.md) | read | Retrieves details for a CardClan card. |

### Cardurl

| Action | Operation | Description |
| --- | --- | --- |
| [Get Card URL](actions/get-card-url.md) | read | Generates a personalized CardClan card URL without sending email. |

### Emailaccount

| Action | Operation | Description |
| --- | --- | --- |
| [List Email Accounts](actions/list-email-accounts.md) | read | Retrieves email accounts configured in CardClan workspaces. |

### Integrationconfig

| Action | Operation | Description |
| --- | --- | --- |
| [Create Integration Configuration](actions/create-integration-configuration.md) | create | Creates a CardClan integration configuration for a card workflow. |
| [Get Configuration by Card](actions/get-configuration-by-card.md) | read | Retrieves a CardClan integration configuration for a card. |
| [Get Integration Configuration](actions/get-integration-configuration.md) | read | Retrieves a CardClan integration configuration by ID. |

### Workflowcard

| Action | Operation | Description |
| --- | --- | --- |
| [List Cards With Workflows](actions/list-cards-with-workflows.md) | read | Retrieves CardClan cards with active integration workflows. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [List Workspaces](actions/list-workspaces.md) | read | Retrieves workspaces accessible to the CardClan integration. |

