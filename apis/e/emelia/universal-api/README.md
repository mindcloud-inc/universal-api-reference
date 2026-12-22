# <img src="https://images.mindcloud.co/apps/icons/images-14_1774634264416.png" alt="Emelia logo" width="28" height="28"> Emelia: Universal API

Automate prospecting campaigns, find leads, and warm up email accounts

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/emelia/latest
- **Category:** Marketing
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://emelia.io
- **Vendor API docs:** https://docs-old.emelia.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Data](actions/get-user-data.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/emelia/actions/get-user-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Create Campaign](actions/create-campaign.md) | create | Creates a new campaign in Emelia. |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves a campaign from Emelia by ID. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaign listings from Emelia. |
| [Pause Campaign](actions/pause-campaign.md) | update | Pauses a campaign in Emelia. |
| [Start Campaign](actions/start-campaign.md) | update | Starts a campaign in Emelia. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contact To Campaign](actions/add-contact-to-campaign.md) | create | Adds a contact to a campaign in Emelia. |
| [Add Contact To List](actions/add-contact-to-list.md) | create | Adds a contact to a list in Emelia. |
| [Remove Contact From Campaign](actions/remove-contact-from-campaign.md) | delete | Deletes a contact from an Emelia campaign by email. |

### Contact List

| Action | Operation | Description |
| --- | --- | --- |
| [List Contact Lists](actions/list-contact-lists.md) | read | Retrieves contact lists from Emelia. |

### Credential

| Action | Operation | Description |
| --- | --- | --- |
| [Create Credential](actions/create-credential.md) | create | Creates LinkedIn scraper credentials in Emelia. |
| [List Credentials](actions/list-credentials.md) | read | Retrieves scraper credentials from Emelia. |
| [Update Credential](actions/update-credential.md) | update | Updates LinkedIn scraper credentials in Emelia. |

### Scrap

| Action | Operation | Description |
| --- | --- | --- |
| [Add Webhook To Scrap](actions/add-webhook-to-scrap.md) | update | Adds a webhook to a scrap in Emelia. |
| [Download Scrap](actions/download-scrap.md) | read | Retrieves a scrap download from Emelia. |
| [Launch Scrap](actions/launch-scrap.md) | create | Creates a scrap in Emelia from a Sales Navigator URL. |
| [List Scraps](actions/list-scraps.md) | read | Retrieves scrap listings from Emelia. |
| [Pause Scrap](actions/pause-scrap.md) | update | Pauses a segmented scrap in Emelia. |
| [Remove Webhook From Scrap](actions/remove-webhook-from-scrap.md) | delete | Deletes a webhook from a scrap in Emelia. |
| [Resume Scrap](actions/resume-scrap.md) | update | Resumes a paused scrap in Emelia. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Data](actions/get-user-data.md) | read | Retrieves user account data from Emelia. |

