# <img src="https://images.mindcloud.co/apps/icons/apple-touch-icon-1_1775061402155.png" alt="Faraday logo" width="28" height="28"> Faraday: Universal API

Faraday's API helps teams predict customer behavior programmatically and manage accounts, traits, streams, usage, and webhook endpoints.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/faraday/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 32
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://faraday.ai
- **Vendor API docs:** https://faraday.ai/docs/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current Account Usage](actions/get-current-account-usage.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/faraday/actions/get-current-account-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (32)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Create Account](actions/create-account.md) | create | Creates a new subaccount in Faraday. |
| [Delete Account](actions/delete-account.md) | delete | Requests deletion of an existing account from Faraday. |
| [List Accounts](actions/list-accounts.md) | read | Retrieves a list of accounts from Faraday. |
| [Retrieve Account](actions/retrieve-account.md) | read | Retrieves a specific account from Faraday. |
| [Retrieve Current Account](actions/retrieve-current-account.md) | read | Retrieves the current account from Faraday. |
| [Update Account](actions/update-account.md) | update | Updates an existing account in Faraday. |

### Billing

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Account Billing](actions/get-current-account-billing.md) | read | Retrieves current account billing details from Faraday. |

### Stream

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Stream](actions/archive-stream.md) | update | Archives an existing stream in Faraday. |
| [Create Stream](actions/create-stream.md) | create | Finds a stream in Faraday, or creates one if needed. |
| [Delete Stream](actions/delete-stream.md) | delete | Deletes an existing stream from Faraday. |
| [Force Update Stream](actions/force-update-stream.md) | update | Triggers a rerun for a stream in Faraday. |
| [Get Stream](actions/get-stream.md) | read | Retrieves a stream from Faraday. |
| [List Streams](actions/list-streams.md) | read | Retrieves a list of streams from Faraday. |
| [Unarchive Stream](actions/unarchive-stream.md) | update | Unarchives an existing stream in Faraday. |

### Stream Analysis

| Action | Operation | Description |
| --- | --- | --- |
| [Get Stream Analysis](actions/get-stream-analysis.md) | read | Retrieves stream event counts from Faraday. |

### Trait

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Trait](actions/archive-trait.md) | update | Archives an existing trait in Faraday. |
| [Create Trait](actions/create-trait.md) | create | Creates a new user-defined trait in Faraday. |
| [Delete Trait](actions/delete-trait.md) | delete | Deletes an existing trait from Faraday. |
| [Force Update Trait](actions/force-update-trait.md) | update | Triggers a rerun for a trait in Faraday. |
| [Get Trait](actions/get-trait.md) | read | Retrieves a trait from Faraday. |
| [List Traits](actions/list-traits.md) | read | Retrieves a list of traits from Faraday. |
| [Unarchive Trait](actions/unarchive-trait.md) | update | Unarchives an existing trait in Faraday. |
| [Update Trait](actions/update-trait.md) | update | Updates an existing trait in Faraday. |

### Trait Analysis

| Action | Operation | Description |
| --- | --- | --- |
| [Get Trait Analysis Dimensions](actions/get-trait-analysis-dimensions.md) | read | Retrieves trait analysis dimensions from Faraday. |

### Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Usage](actions/get-account-usage.md) | read | Retrieves account usage metrics from Faraday. |
| [Get Current Account Usage](actions/get-current-account-usage.md) | read | Retrieves current account usage metrics from Faraday. |
| [Get Usage Stats](actions/get-usage-stats.md) | read | Retrieves account usage stats from Faraday. |

### Webhook Endpoint

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook Endpoint](actions/create-webhook-endpoint.md) | create | Creates a new webhook endpoint in Faraday. |
| [Delete Webhook Endpoint](actions/delete-webhook-endpoint.md) | delete | Deletes an existing webhook endpoint from Faraday. |
| [List Webhook Endpoints](actions/list-webhook-endpoints.md) | read | Retrieves a list of webhook endpoints from Faraday. |
| [Retrieve Webhook Endpoint](actions/retrieve-webhook-endpoint.md) | read | Retrieves a webhook endpoint from Faraday. |
| [Update Webhook Endpoint](actions/update-webhook-endpoint.md) | update | Updates an existing webhook endpoint in Faraday. |

