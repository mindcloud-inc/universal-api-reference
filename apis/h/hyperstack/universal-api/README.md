# <img src="https://images.mindcloud.co/apps/icons/images-13_1774633574888.png" alt="Hyperstack Certificates logo" width="28" height="28"> Hyperstack Certificates: Universal API

Manage Hyperstack credentials, groups, recipients, and webhook subscriptions

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/hyperstack/latest
- **Category:** IT Operations / Security & Identity
- **Actions:** 16
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://thehyperstack.com
- **Vendor API docs:** https://thehyperstack.com/docs/api-guide/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Authenticate](actions/authenticate.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hyperstack/actions/authenticate/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (16)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Authenticate](actions/authenticate.md) | read |  |

### Credential

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Credential Draft](actions/generate-credential-draft.md) | create |  |
| [Issue Credential](actions/issue-credential.md) | create |  |
| [List All Credentials](actions/list-all-credentials.md) | read |  |
| [Publish Credential](actions/publish-credential.md) | update |  |
| [Search Credentials](actions/search-credentials.md) | read |  |
| [Update Credential](actions/update-credential.md) | update |  |
| [View Credential](actions/view-credential.md) | read |  |

### Credential Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Credential Group](actions/create-credential-group.md) | create |  |
| [List All Groups](actions/list-all-groups.md) | read |  |
| [Search Groups](actions/search-groups.md) | read |  |
| [Update Credential Group](actions/update-credential-group.md) | update |  |
| [View Credential Group](actions/view-credential-group.md) | read |  |

### Recipient

| Action | Operation | Description |
| --- | --- | --- |
| [Update Recipient](actions/update-recipient.md) | update |  |

### Webhook Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Subscribe to Webhook](actions/subscribe-to-webhook.md) | create |  |
| [Unsubscribe from Webhook](actions/unsubscribe-from-webhook.md) | delete |  |

