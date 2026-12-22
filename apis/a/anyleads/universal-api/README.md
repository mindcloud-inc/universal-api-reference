# <img src="https://images.mindcloud.co/apps/icons/anyleads-icon-square_1775493932985.png" alt="Anyleads logo" width="28" height="28"> Anyleads: Universal API

Anyleads provides webhook-based lead enrichment, email verification, prospecting, campaign management, and contact sync actions for sales and marketing workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/anyleads/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 16
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://anyleads.com
- **Vendor API docs:** https://docs.anyleads.com/products/en

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Verify Email State](actions/verify-email-state.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/anyleads/actions/verify-email-state/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "ava@example.com"
  }
}'
```

## Actions (16)

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves a list of campaigns from Anyleads. |

### Campaign Replies

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign Replies](actions/get-campaign-replies.md) | read | Retrieves replies for a campaign from Anyleads. |

### Campaign Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign Stats](actions/get-campaign-stats.md) | read | Retrieves statistics for a campaign from Anyleads. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Convert Company Names](actions/convert-company-names.md) | read | Retrieves domain data for a company name from Anyleads. |
| [Enrich Company](actions/enrich-company.md) | read | Retrieves enriched company data from Anyleads. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Anyleads. |
| [Set Contact Converted](actions/set-contact-converted.md) | update | Updates a contact as converted in Anyleads. |
| [Stop Sending Email To Prospect](actions/stop-sending-email-to-prospect.md) | update | Updates a prospect to stop receiving emails in Anyleads. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Anyleads. |
| [Update Contact Scoring](actions/update-contact-scoring.md) | update | Updates an existing contact's scoring in Anyleads. |

### Domain Unsubscribe

| Action | Operation | Description |
| --- | --- | --- |
| [Add Domain Unsubscribe](actions/add-domain-unsubscribe.md) | create | Creates a domain unsubscribe entry in Anyleads. |

### Email Unsubscribe

| Action | Operation | Description |
| --- | --- | --- |
| [Add Email Unsubscribe](actions/add-email-unsubscribe.md) | create | Creates an email unsubscribe entry in Anyleads. |

### Email Verification

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Email State](actions/verify-email-state.md) | read | Retrieves email verification status from Anyleads. |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Find Emails By Name And Domain](actions/find-emails-by-name-and-domain.md) | read | Finds emails in Anyleads by name and domain. |

### Lead Replies

| Action | Operation | Description |
| --- | --- | --- |
| [Get Lead Replies](actions/get-lead-replies.md) | read | Retrieves replies for a lead from Anyleads. |

### Website

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Emails From URLs](actions/extract-emails-from-urls.md) | read | Retrieves emails from a website URL in Anyleads. |

