# <img src="https://images.mindcloud.co/apps/icons/images-7_1774381575883.jpeg" alt="SparkPost logo" width="28" height="28"> SparkPost: Universal API

SparkPost is an email delivery platform for sending, managing, and analyzing transactional and marketing email.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sparkPost/latest
- **Category:** Communication / Email Communications
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.sparkpost.com/
- **Vendor API docs:** https://developers.sparkpost.com/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Retrieve Account](actions/retrieve-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sparkPost/actions/retrieve-account/run" \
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
| [Retrieve Account](actions/retrieve-account.md) | read |  |
| [Update Account](actions/update-account.md) | update |  |

### Recipient List

| Action | Operation | Description |
| --- | --- | --- |
| [Create Recipient List](actions/create-recipient-list.md) | create |  |
| [List Recipient Lists](actions/list-recipient-lists.md) | read |  |
| [Retrieve Recipient List](actions/retrieve-recipient-list.md) | read |  |

### Sending Domain

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sending Domain](actions/create-sending-domain.md) | create |  |
| [List Sending Domains](actions/list-sending-domains.md) | read |  |
| [Retrieve Sending Domain](actions/retrieve-sending-domain.md) | read |  |
| [Update Sending Domain](actions/update-sending-domain.md) | update |  |

### Sending Domain Verification

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Sending Domain](actions/verify-sending-domain.md) | update |  |

### Subaccount

| Action | Operation | Description |
| --- | --- | --- |
| [List Subaccounts](actions/list-subaccounts.md) | read |  |

### Subaccounts Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Subaccounts Summary](actions/retrieve-subaccounts-summary.md) | read |  |

### Suppression

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Suppression](actions/retrieve-suppression.md) | read |  |
| [Search Suppressions](actions/search-suppressions.md) | read |  |

### Suppression Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Suppression Summary](actions/retrieve-suppression-summary.md) | read |  |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template](actions/create-template.md) | create |  |
| [List Templates](actions/list-templates.md) | read |  |
| [Retrieve Template](actions/retrieve-template.md) | read |  |
| [Update Draft Template](actions/update-draft-template.md) | update |  |

### Template Preview

| Action | Operation | Description |
| --- | --- | --- |
| [Preview Template](actions/preview-template.md) | read |  |

### Tracking Domain

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tracking Domain](actions/create-tracking-domain.md) | create |  |
| [List Tracking Domains](actions/list-tracking-domains.md) | read |  |
| [Retrieve Tracking Domain](actions/retrieve-tracking-domain.md) | read |  |
| [Update Tracking Domain](actions/update-tracking-domain.md) | update |  |

### Tracking Domain Certificate Eligibility

| Action | Operation | Description |
| --- | --- | --- |
| [Check Tracking Domain Certificate Eligibility](actions/check-tracking-domain-certificate-eligibility.md) | read |  |

### Tracking Domain Verification

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Tracking Domain](actions/verify-tracking-domain.md) | update |  |

### Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Usage](actions/retrieve-usage.md) | read |  |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [List Webhooks](actions/list-webhooks.md) | read |  |

### Webhook Event Documentation

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Webhook Event Documentation](actions/retrieve-webhook-event-documentation.md) | read |  |

### Webhook Event Samples

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Webhook Event Samples](actions/retrieve-webhook-event-samples.md) | read |  |

