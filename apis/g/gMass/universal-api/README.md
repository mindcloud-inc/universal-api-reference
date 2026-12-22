# <img src="https://images.mindcloud.co/apps/icons/g-mass_1774631227427.png" alt="GMass logo" width="28" height="28"> GMass: Universal API

Create campaigns, manage lists, and track email engagement

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/gMass/latest
- **Category:** Marketing
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.gmass.co
- **Vendor API docs:** https://api.gmass.co/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User](actions/get-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gMass/actions/get-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves a GMass campaign and its aggregate statistics. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves GMass campaigns and their aggregate statistics. |
| [List Campaigns For Zapier](actions/list-campaigns-for-zapier.md) | read | Retrieves GMass campaigns available for Zapier. |
| [Send Campaign From Draft](actions/send-campaign-from-draft.md) | create | Creates and sends a GMass campaign from a draft. |

### Campaign Block

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaign Blocks](actions/list-campaign-blocks.md) | read | Retrieves blocked recipients from a GMass campaign. |

### Campaign Bounce

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaign Bounces](actions/list-campaign-bounces.md) | read | Retrieves recipients whose emails bounced in a GMass campaign. |

### Campaign Click

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaign Clicks](actions/list-campaign-clicks.md) | read | Retrieves recipients who clicked links in a GMass campaign. |

### Campaign Draft

| Action | Operation | Description |
| --- | --- | --- |
| [Create Campaign Draft](actions/create-campaign-draft.md) | create | Creates a Gmail draft for a GMass campaign. |

### Campaign Open

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaign Opens](actions/list-campaign-opens.md) | read | Retrieves recipients who opened a GMass campaign. |

### Campaign Recipient

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaign Recipients](actions/list-campaign-recipients.md) | read | Retrieves recipients from a GMass campaign. |

### Campaign Reply

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaign Replies](actions/list-campaign-replies.md) | read | Retrieves recipients who replied to a GMass campaign. |

### Campaign Unsubscribe

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaign Unsubscribes](actions/list-campaign-unsubscribes.md) | read | Retrieves recipients who unsubscribed from a GMass campaign. |

### Email

| Action | Operation | Description |
| --- | --- | --- |
| [Send Transactional Email](actions/send-transactional-email.md) | create | Sends a transactional email through GMass. |

### Google Sheet

| Action | Operation | Description |
| --- | --- | --- |
| [List Google Sheets](actions/list-google-sheets.md) | read | Retrieves Google Sheets connected to GMass. |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [Create Email List](actions/create-email-list.md) | create | Creates an email list in GMass. |
| [List Email Lists](actions/list-email-lists.md) | read | Retrieves email lists from your GMass account. |

### Sample Bounce

| Action | Operation | Description |
| --- | --- | --- |
| [List Sample Bounces](actions/list-sample-bounces.md) | read | Retrieves sample bounces from your GMass account. |

### Sample Click

| Action | Operation | Description |
| --- | --- | --- |
| [List Sample Clicks](actions/list-sample-clicks.md) | read | Retrieves sample clicks from your GMass account. |

### Sample Open

| Action | Operation | Description |
| --- | --- | --- |
| [List Sample Opens](actions/list-sample-opens.md) | read | Retrieves sample opens from your GMass account. |

### Sample Reply

| Action | Operation | Description |
| --- | --- | --- |
| [List Sample Replies](actions/list-sample-replies.md) | read | Retrieves sample replies from your GMass account. |

### Sample Unsubscribe

| Action | Operation | Description |
| --- | --- | --- |
| [List Sample Unsubscribes](actions/list-sample-unsubscribes.md) | read | Retrieves sample unsubscribes from your GMass account. |

### Unsubscribe

| Action | Operation | Description |
| --- | --- | --- |
| [Add Account Unsubscribe](actions/add-account-unsubscribe.md) | create | Adds an address to your GMass unsubscribe list. |
| [Add Campaign Unsubscribe](actions/add-campaign-unsubscribe.md) | create | Suppresses an email address for a GMass campaign. |
| [Remove Account Unsubscribe](actions/remove-account-unsubscribe.md) | delete | Deletes an address from your GMass unsubscribe list. |

### Unsubscribed Domain

| Action | Operation | Description |
| --- | --- | --- |
| [Add Unsubscribed Domain](actions/add-unsubscribed-domain.md) | create | Unsubscribes a domain from your GMass account. |
| [List Unsubscribed Domains](actions/list-unsubscribed-domains.md) | read | Retrieves unsubscribed domains from your GMass account. |
| [Remove Unsubscribed Domain](actions/remove-unsubscribed-domain.md) | delete | Deletes an unsubscribed domain from GMass. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves your current GMass account information. |

### Warmup Stat

| Action | Operation | Description |
| --- | --- | --- |
| [Get Warmup Stats](actions/get-warmup-stats.md) | read | Retrieves warmup stats for your GMass account. |

### Worksheet

| Action | Operation | Description |
| --- | --- | --- |
| [List Sheet Worksheets](actions/list-sheet-worksheets.md) | read | Retrieves worksheets from a connected Google Sheet in GMass. |

