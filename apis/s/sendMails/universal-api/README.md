# <img src="https://images.mindcloud.co/apps/icons/cropped-send-mails-icon-1_1774534875050.png" alt="SendMails logo" width="28" height="28"> SendMails: Universal API

Email marketing and automation platform for managing lists, campaigns, subscribers, and contact growth.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sendMails/latest
- **Category:** Communication / Email Communications
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://sendmails.io/
- **Vendor API docs:** https://sendmails.io/docs/campaigns-apis-by-sendmails-io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Lists](actions/get-lists.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sendMails/actions/get-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Create Campaign](actions/create-campaign.md) | create | Creates a new campaign in SendMails. |
| [Delete Campaign](actions/delete-campaign.md) | delete | Deletes an existing campaign from SendMails. |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves a campaign from SendMails by ID. |
| [Get Campaigns](actions/get-campaigns.md) | read | Retrieves a list of campaigns from SendMails. |
| [Pause Campaign](actions/pause-campaign.md) | update | Pauses a campaign in SendMails. |
| [Resume Campaign](actions/resume-campaign.md) | update | Resumes a campaign in SendMails. |
| [Run Campaign](actions/run-campaign.md) | update | Runs a campaign in SendMails. |
| [Update Campaign](actions/update-campaign.md) | update | Updates an existing campaign in SendMails. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Upload File By Url](actions/upload-file-by-url.md) | create | Uploads a file to SendMails from a URL. |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [Create List](actions/create-list.md) | create | Creates a new list in SendMails. |
| [Delete List](actions/delete-list.md) | delete | Deletes an existing list from SendMails. |
| [Get List](actions/get-list.md) | read | Retrieves a list from SendMails by ID. |
| [Get Lists](actions/get-lists.md) | read | Retrieves a list of lists from SendMails. |

### Listfield

| Action | Operation | Description |
| --- | --- | --- |
| [Add List Field](actions/add-list-field.md) | create | Adds a custom field to a list in SendMails. |

### Logintoken

| Action | Operation | Description |
| --- | --- | --- |
| [Get Login Token](actions/get-login-token.md) | create | Generates a one-time login token in SendMails. |

### Subscriber

| Action | Operation | Description |
| --- | --- | --- |
| [Add Subscriber Tags](actions/add-subscriber-tags.md) | update | Adds tags to a subscriber in SendMails. |
| [Create Subscriber](actions/create-subscriber.md) | create | Creates a new subscriber in SendMails. |
| [Delete Subscriber](actions/delete-subscriber.md) | delete | Deletes an existing subscriber from SendMails. |
| [Find Subscribers By Email](actions/find-subscribers-by-email.md) | read | Finds subscribers in SendMails by email address. |
| [Get Subscriber](actions/get-subscriber.md) | read | Retrieves a subscriber from SendMails by ID. |
| [Get Subscribers](actions/get-subscribers.md) | read | Retrieves a list of subscribers from SendMails. |
| [Subscribe Subscriber](actions/subscribe-subscriber.md) | update | Subscribes a subscriber to a list in SendMails. |
| [Unsubscribe Subscriber](actions/unsubscribe-subscriber.md) | update | Unsubscribes a subscriber from a list in SendMails. |
| [Update Subscriber](actions/update-subscriber.md) | update | Updates an existing subscriber in SendMails. |

