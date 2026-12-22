# <img src="https://images.mindcloud.co/apps/icons/97155797_1781291195734.png" alt="CampaignKit logo" width="28" height="28"> CampaignKit: Universal API

Validate email addresses, run bulk verification jobs, retrieve job results, find professional email addresses, and manage webhook subscriptions in CampaignKit.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/campaignKit/latest
- **Category:** Communication / Email Communications
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://campaignkit.cc
- **Vendor API docs:** https://campaignkit.cc/docs/api/email-validation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Validate Emails](actions/validate-emails.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/campaignKit/actions/validate-emails/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "emails[]": [
      "ava@example.com"
    ]
  }
}'
```

## Actions (13)

### Emails

| Action | Operation | Description |
| --- | --- | --- |
| [Find Emails](actions/find-emails.md) | read | Finds professional email addresses in CampaignKit by name and domain. |
| [Get Validation Job Results](actions/get-validation-job-results.md) | read | Retrieves paginated validation job results from CampaignKit. |
| [Validate Emails](actions/validate-emails.md) | read | Validates one or more email addresses in CampaignKit. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Download Validation Job Results](actions/download-validation-job-results.md) | read | Downloads validation job results from CampaignKit as a CSV file. |

### Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Create Validation Job](actions/create-validation-job.md) | create | Creates a bulk email validation job in CampaignKit. |
| [Delete Validation Job](actions/delete-validation-job.md) | delete | Deletes an existing validation job from CampaignKit. |
| [Get Validation Job](actions/get-validation-job.md) | read | Retrieves a validation job from CampaignKit by ID. |
| [List Validation Jobs](actions/list-validation-jobs.md) | read | Retrieves bulk email validation jobs from CampaignKit. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook subscription in CampaignKit. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook subscription from CampaignKit. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook subscription from CampaignKit by ID. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhook subscriptions from your CampaignKit account. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook subscription in CampaignKit. |

