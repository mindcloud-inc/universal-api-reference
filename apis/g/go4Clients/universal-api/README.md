# <img src="https://images.mindcloud.co/apps/icons/go4clients_1776096998206.png" alt="Go4Clients logo" width="28" height="28"> Go4Clients: Universal API

Create campaigns, send SMS and emails, and track analytics

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/go4Clients/latest
- **Category:** Marketing
- **Actions:** 29
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://go4clients.com/
- **Vendor API docs:** https://apidoc.go4clients.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Balance](actions/get-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/go4Clients/actions/get-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (29)

### 2fa Challenge

| Action | Operation | Description |
| --- | --- | --- |
| [Create 2FA Challenge](actions/create2-fa-challenge.md) | create | Creates a two-factor authentication challenge in Go4Clients. |
| [Validate 2FA Challenge](actions/validate2-fa-challenge.md) | update | Validates a Go4Clients two-factor authentication code. |

### Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Balance](actions/get-balance.md) | read | Retrieves plan and wallet balances from Go4Clients. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Go4Clients. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Go4Clients. |
| [Search Contacts](actions/search-contacts.md) | read | Finds contacts in Go4Clients by search filters. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Go4Clients. |

### Email Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Add Email to Campaign](actions/add-email-to-campaign.md) | update | Adds email recipients to an existing Go4Clients campaign. |
| [Create Email Campaign](actions/create-email-campaign.md) | create | Creates a new email campaign in Go4Clients. |
| [Get Email Campaign](actions/get-email-campaign.md) | read | Retrieves an email campaign from Go4Clients. |
| [Update Email Campaign](actions/update-email-campaign.md) | update | Updates an existing email campaign in Go4Clients. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create | Creates a new contact group in Go4Clients. |
| [Get Group](actions/get-group.md) | read | Retrieves a contact group from Go4Clients. |
| [List Groups](actions/list-groups.md) | read | Retrieves contact groups from Go4Clients. |
| [Update Group](actions/update-group.md) | update | Updates an existing contact group in Go4Clients. |

### Phone Numbers

| Action | Operation | Description |
| --- | --- | --- |
| [List Blacklist Entries](actions/list-blacklist-entries.md) | read | Retrieves blacklist entries from Go4Clients. |
| [Number Lookup](actions/number-lookup.md) | read | Retrieves phone number lookup details from Go4Clients. |
| [Search Blacklist Entries](actions/search-blacklist-entries.md) | read | Finds blacklist entries in Go4Clients by search filters. |

### Prices

| Action | Operation | Description |
| --- | --- | --- |
| [Get SMS Pricing](actions/get-sms-pricing.md) | read | Retrieves SMS pricing details from Go4Clients. |
| [Get Voice Pricing](actions/get-voice-pricing.md) | read | Retrieves voice pricing details from Go4Clients. |

### Shortlink

| Action | Operation | Description |
| --- | --- | --- |
| [Create Single Shortlink](actions/create-single-shortlink.md) | create | Creates a shortlink without a campaign in Go4Clients. |

### Shortlink Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Shortlink Analytics](actions/get-shortlink-analytics.md) | read | Retrieves shortlink campaign analytics from Go4Clients. |

### Shortlink Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Add Shortlink to Campaign](actions/add-shortlink-to-campaign.md) | update | Adds shortlinks to an existing Go4Clients campaign. |
| [Create Shortlink Campaign](actions/create-shortlink-campaign.md) | create | Creates a new shortlink campaign in Go4Clients. |

### Voice Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Voice Analytics](actions/get-voice-analytics.md) | read | Retrieves voice campaign analytics from Go4Clients. |

### Voice Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Add Calls to Voice Campaign](actions/add-calls-to-voice-campaign.md) | update | Adds calls to an existing Go4Clients voice campaign. |
| [Add Personalized IVR](actions/add-personalized-ivr.md) | update | Adds a personalized IVR to a Go4Clients voice campaign. |
| [Create Voice Campaign](actions/create-voice-campaign.md) | create | Creates a new voice campaign in Go4Clients. |

### Voice Event

| Action | Operation | Description |
| --- | --- | --- |
| [Create and Send Voice](actions/create-and-send-voice.md) | create | Creates a campaign and sends voice calls in Go4Clients. |

