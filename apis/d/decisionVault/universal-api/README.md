# <img src="https://images.mindcloud.co/apps/icons/decision-vault_1774470984794.png" alt="DecisionVault logo" width="28" height="28"> DecisionVault: Universal API

Manage DecisionVault matters, questionnaires, documents, and webhooks

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/decisionVault/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 17
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://decisionvault.com
- **Vendor API docs:** https://docs.decisionvault.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Matters](actions/list-matters.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/decisionVault/actions/list-matters/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (17)

### Asset

| Action | Operation | Description |
| --- | --- | --- |
| [List Assets for Matter](actions/list-assets-for-matter.md) | read | Retrieves assets for a matter in DecisionVault. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [List Clients for Matter](actions/list-clients-for-matter.md) | read | Retrieves clients for a matter in DecisionVault. |
| [List Contacts for Matter](actions/list-contacts-for-matter.md) | read | Retrieves contacts for a matter in DecisionVault. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Get Document](actions/get-document.md) | read | Retrieves a document from DecisionVault by ID. |
| [List Documents for Matter](actions/list-documents-for-matter.md) | read | Retrieves documents for a matter in DecisionVault. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event](actions/get-event.md) | read | Retrieves an event from DecisionVault by ID. |
| [List Events](actions/list-events.md) | read | Retrieves events from your firm in DecisionVault. |

### Financial Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Financial Categories](actions/list-financial-categories.md) | read | Retrieves financial categories available in DecisionVault. |

### Financial Document

| Action | Operation | Description |
| --- | --- | --- |
| [List Financial Documents for Matter](actions/list-financial-documents-for-matter.md) | read | Retrieves financial documents for a matter in DecisionVault. |

### Matter

| Action | Operation | Description |
| --- | --- | --- |
| [Create Matter](actions/create-matter.md) | create | Creates a matter in DecisionVault and returns an invite link. |
| [Get Matter](actions/get-matter.md) | read | Retrieves a matter from DecisionVault by ID. |
| [List Matters](actions/list-matters.md) | read | Retrieves matters from your firm in DecisionVault. |

### Questionnaire

| Action | Operation | Description |
| --- | --- | --- |
| [Get Questionnaire](actions/get-questionnaire.md) | read | Retrieves a questionnaire from DecisionVault by ID. |
| [List Questionnaires](actions/list-questionnaires.md) | read | Retrieves questionnaires from your firm in DecisionVault. |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook Subscription](actions/create-webhook-subscription.md) | create | Creates a webhook subscription in DecisionVault for an event type. |
| [Delete Webhook Subscription](actions/delete-webhook-subscription.md) | delete | Deletes a webhook subscription from DecisionVault. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves a user from DecisionVault by ID. |

