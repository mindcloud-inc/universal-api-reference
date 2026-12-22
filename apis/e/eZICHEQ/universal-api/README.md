# <img src="https://images.mindcloud.co/apps/icons/e-zicheq_1775220780844.png" alt="EZICHEQ logo" width="28" height="28"> EZICHEQ: Universal API

EZICHEQ safety net testing and asset tagging API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/eZICHEQ/latest
- **Category:** Support / Field Service
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://ezicheq.com
- **Vendor API docs:** https://developer.ezicheq.com/docs/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Test Connection](actions/test-connection.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eZICHEQ/actions/test-connection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves your EZICHEQ account details. |

### Check

| Action | Operation | Description |
| --- | --- | --- |
| [Get Check](actions/get-check.md) | read | Retrieves a certified check from EZICHEQ. |
| [List Checks](actions/list-checks.md) | read | Retrieves certified checks from EZICHEQ. |

### Checklists

| Action | Operation | Description |
| --- | --- | --- |
| [Get Checklist](actions/get-checklist.md) | read | Retrieves a checklist from EZICHEQ. |
| [List Checklists](actions/list-checklists.md) | read | Retrieves checklists from EZICHEQ. |

### Item Type

| Action | Operation | Description |
| --- | --- | --- |
| [Get Item Type](actions/get-item-type.md) | read | Retrieves an item type from EZICHEQ. |
| [List Item Types](actions/list-item-types.md) | read | Retrieves item types from EZICHEQ. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Create Item](actions/create-item.md) | create | Creates an item in EZICHEQ. |
| [Delete Item](actions/delete-item.md) | delete | Deletes an item from EZICHEQ. |
| [Get Item](actions/get-item.md) | read | Retrieves an item from EZICHEQ. |
| [List Items](actions/list-items.md) | read | Retrieves items from EZICHEQ. |
| [Update Item](actions/update-item.md) | update | Updates an item in EZICHEQ. |

### Labels

| Action | Operation | Description |
| --- | --- | --- |
| [Create Label](actions/create-label.md) | create |  |
| [Delete Label](actions/delete-label.md) | delete |  |
| [Get Label](actions/get-label.md) | read | Retrieves a label from EZICHEQ. |
| [List Labels](actions/list-labels.md) | read |  |
| [Update Label](actions/update-label.md) | update | Updates a label in EZICHEQ. |

### Self Check

| Action | Operation | Description |
| --- | --- | --- |
| [Get Self Check](actions/get-self-check.md) | read | Retrieves a self check from EZICHEQ. |
| [List Self Checks](actions/list-self-checks.md) | read | Retrieves self checks from EZICHEQ. |

### Test

| Action | Operation | Description |
| --- | --- | --- |
| [Create Test](actions/create-test.md) | create |  |
| [Delete Test](actions/delete-test.md) | delete |  |
| [Update Test](actions/update-test.md) | update |  |

### Test Connection

| Action | Operation | Description |
| --- | --- | --- |
| [Test Connection](actions/test-connection.md) | read | Tests your EZICHEQ connection. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves a user from EZICHEQ. |
| [List Users](actions/list-users.md) | read | Retrieves users from EZICHEQ. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a webhook in EZICHEQ. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes a webhook from EZICHEQ. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook from EZICHEQ. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from EZICHEQ. |
| [Update Webhook](actions/update-webhook.md) | update | Updates a webhook in EZICHEQ. |

