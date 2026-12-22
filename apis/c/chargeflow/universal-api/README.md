# <img src="https://images.mindcloud.co/apps/icons/chargeflow_1774894191987.png" alt="Chargeflow logo" width="28" height="28"> Chargeflow: Universal API

Automate chargebacks, alerts, disputes, webhooks, evidence generation, and Chargeflow Connect account operations through the Chargeflow public API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/chargeflow/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 34
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.chargeflow.io/
- **Vendor API docs:** https://docs.chargeflow.io/reference/api-overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Verify Access Key](actions/verify-access-key.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chargeflow/actions/verify-access-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (34)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Create Account](actions/create-account.md) | create | Creates a new Chargeflow Connect account. |
| [Get Account By ID](actions/get-account-by-id.md) | read | Retrieves an existing Chargeflow Connect account. |
| [List Accounts](actions/list-accounts.md) | read | Retrieves Chargeflow Connect accounts from your workspace. |
| [Update Account](actions/update-account.md) | update | Updates an existing Chargeflow Connect account. |

### Alert

| Action | Operation | Description |
| --- | --- | --- |
| [Get Alert By ID](actions/get-alert-by-id.md) | read | Retrieves an existing alert from Chargeflow. |
| [List Alerts](actions/list-alerts.md) | read | Retrieves alerts from your Chargeflow account. |
| [Update Alert Outcome](actions/update-alert-outcome.md) | update | Updates an existing alert outcome in Chargeflow. |

### Customer Communication

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer Communication](actions/create-customer-communication.md) | create | Creates customer communication records in Chargeflow. |

### Data Subject Removal Request

| Action | Operation | Description |
| --- | --- | --- |
| [Create Data Subject Removal Request](actions/create-data-subject-removal-request.md) | create | Creates a data subject removal request in Chargeflow. |
| [Get Removal Request Status](actions/get-removal-request-status.md) | read | Retrieves a data removal request status from Chargeflow. |

### Dispute

| Action | Operation | Description |
| --- | --- | --- |
| [Enrich Dispute](actions/enrich-dispute.md) | update | Enriches an existing dispute in Chargeflow. |
| [Get Dispute By ID](actions/get-dispute-by-id.md) | read | Retrieves an existing dispute from Chargeflow. |
| [List Disputes](actions/list-disputes.md) | read | Retrieves disputes from your Chargeflow account. |
| [Update Dispute Order](actions/update-dispute-order.md) | update | Updates dispute order details in Chargeflow. |
| [Upload Evidence](actions/upload-evidence.md) | create | Uploads evidence for an existing dispute in Chargeflow. |

### Evidence

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Evidence](actions/generate-evidence.md) | create | Generates evidence for an existing dispute in Chargeflow. |
| [Get Evidence By ID](actions/get-evidence-by-id.md) | read | Retrieves existing dispute evidence from Chargeflow. |
| [List Evidence](actions/list-evidence.md) | read | Retrieves dispute evidence from your Chargeflow account. |

### Health Check

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Access Key](actions/validate-access-key.md) | read |  |
| [Verify Access Key](actions/verify-access-key.md) | read | Verifies a Chargeflow API access key. |
| [Verify Service Health](actions/verify-service-health.md) | read | Checks the current Chargeflow service health status. |

### Integration

| Action | Operation | Description |
| --- | --- | --- |
| [Create Integration](actions/create-integration.md) | create | Creates a new integration in Chargeflow. |
| [Get Integration By ID](actions/get-integration-by-id.md) | read | Retrieves an existing integration from Chargeflow. |
| [List Integrations](actions/list-integrations.md) | read | Retrieves integrations from your Chargeflow account. |
| [Revoke Integration Access](actions/revoke-integration-access.md) | delete | Revokes access for an existing Chargeflow integration. |
| [Update Integration](actions/update-integration.md) | update | Updates an existing integration in Chargeflow. |

### Merchant Dispute

| Action | Operation | Description |
| --- | --- | --- |
| [Create Dispute](actions/create-dispute.md) | create | Creates a new dispute in Chargeflow. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order](actions/create-order.md) | create | Creates a new dispute order in Chargeflow. |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subscription](actions/create-subscription.md) | create | Creates a new dispute subscription in Chargeflow. |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Create Transaction](actions/create-transaction.md) | create | Creates a new dispute transaction in Chargeflow. |

### User Event Log

| Action | Operation | Description |
| --- | --- | --- |
| [Create User Event Log](actions/create-user-event-log.md) | create | Creates a user event log in Chargeflow. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Chargeflow. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from Chargeflow. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from your Chargeflow account. |

