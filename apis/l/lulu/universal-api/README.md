# <img src="https://images.mindcloud.co/apps/icons/lulu_1775166176786.png" alt="Lulu logo" width="28" height="28"> Lulu: Universal API

Lulu Print API for print-job creation, pricing, file validation, shipping options, and webhook management across Lulu production and sandbox environments.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/lulu/latest
- **Category:** Commerce
- **Actions:** 22
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.lulu.com
- **Vendor API docs:** https://api.lulu.com/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Print Jobs](actions/list-print-jobs.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lulu/actions/list-print-jobs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (22)

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Calculate Cover Dimensions](actions/calculate-cover-dimensions.md) | read | Calculates cover dimensions in Lulu. |
| [Get Cover Validation](actions/get-cover-validation.md) | read | Retrieves a cover validation record from Lulu. |
| [Get Interior Validation](actions/get-interior-validation.md) | read | Retrieves an interior validation record from Lulu. |
| [Validate Cover](actions/validate-cover.md) | create | Validates a cover file in Lulu. |
| [Validate Interior](actions/validate-interior.md) | create | Validates an interior file in Lulu. |

### Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Print Job](actions/cancel-print-job.md) | delete | Cancels a print job in Lulu. |
| [Create Print Job](actions/create-print-job.md) | create | Creates a new print job in Lulu. |
| [Get Print Job](actions/get-print-job.md) | read | Retrieves a print job from Lulu. |
| [List Print Jobs](actions/list-print-jobs.md) | read | Retrieves print jobs from Lulu. |
| [Reprint Print Job](actions/reprint-print-job.md) | create | Creates a reprint of a print job in Lulu. |

### Prices

| Action | Operation | Description |
| --- | --- | --- |
| [Create Print Job Cost Calculation](actions/create-print-job-cost-calculation.md) | read | Calculates print job costs in Lulu. |
| [Get Print Job Costs](actions/get-print-job-costs.md) | read | Retrieves costs for a print job from Lulu. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Print Job Statistics](actions/get-print-job-statistics.md) | read | Retrieves print job statistics from Lulu. |

### Shipments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Shipping Options](actions/get-shipping-options.md) | read | Retrieves shipping options from Lulu. |

### Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [Get Print Job Status](actions/get-print-job-status.md) | read | Retrieves the status of a print job from Lulu. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Lulu. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from Lulu. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook from Lulu. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from Lulu. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in Lulu. |

### Webhook Events

| Action | Operation | Description |
| --- | --- | --- |
| [List Webhook Submissions](actions/list-webhook-submissions.md) | read | Retrieves webhook submissions from Lulu. |
| [Test Webhook Submission](actions/test-webhook-submission.md) | create | Creates a test webhook submission in Lulu. |

