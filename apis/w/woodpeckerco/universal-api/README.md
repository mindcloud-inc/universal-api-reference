# <img src="https://images.mindcloud.co/apps/icons/images_1773435340863.jpeg" alt="Woodpecker.co logo" width="28" height="28"> Woodpecker.co: Universal API

Woodpecker: Manage outreach campaigns, prospects, mailboxes, and inbox replies

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/woodpeckerco/latest
- **Category:** Marketing
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://woodpecker.co/
- **Vendor API docs:** https://developers.woodpecker.co/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/woodpeckerco/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Add Campaign Step](actions/add-campaign-step.md) | create | Adds a campaign step in Woodpecker. |
| [Create Campaign](actions/create-campaign.md) | create | Creates a new campaign in Woodpecker. |
| [Delete Campaign](actions/delete-campaign.md) | delete | Deletes an existing campaign from Woodpecker. |
| [Edit Campaign](actions/edit-campaign.md) | update | Makes a Woodpecker campaign editable for changes. |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves a single campaign from Woodpecker. |
| [Get Campaign Statistics](actions/get-campaign-statistics.md) | read | Retrieves statistics for a Woodpecker campaign. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns from Woodpecker, optionally filtered by status. |
| [Pause Campaign](actions/pause-campaign.md) | update | Pauses an active campaign in Woodpecker. |
| [Run Campaign](actions/run-campaign.md) | update | Starts an existing campaign in Woodpecker. |
| [Stop Campaign](actions/stop-campaign.md) | update | Stops an existing campaign in Woodpecker. |
| [Update Campaign Settings](actions/update-campaign-settings.md) | update | Updates campaign-wide settings in your Woodpecker account. |
| [Update Campaign Step](actions/update-campaign-step.md) | update | Updates delivery times for a Woodpecker campaign step. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Add Prospects To Campaign](actions/add-prospects-to-campaign.md) | create | Adds prospects to a Woodpecker campaign. |
| [Add Prospects To Database](actions/add-prospects-to-database.md) | create | Creates prospects in the Woodpecker database. |
| [Delete Prospects](actions/delete-prospects.md) | delete | Deletes prospects from Woodpecker or removes them from campaigns. |
| [List Campaign Prospects](actions/list-campaign-prospects.md) | read | Retrieves prospects from a Woodpecker campaign. |
| [List Prospects](actions/list-prospects.md) | read | Retrieves prospects from the Woodpecker database. |
| [Search Prospects](actions/search-prospects.md) | read | Finds prospects in Woodpecker by search filters. |
| [Update Prospects In Campaign](actions/update-prospects-in-campaign.md) | update | Updates prospects in a Woodpecker campaign. |
| [Update Prospects In Database](actions/update-prospects-in-database.md) | update | Updates prospects in the Woodpecker database. |

### Emails

| Action | Operation | Description |
| --- | --- | --- |
| [Add Mailboxes In Bulk](actions/add-mailboxes-in-bulk.md) | create | Creates one or more mailboxes in Woodpecker. |
| [Get Mailbox](actions/get-mailbox.md) | read | Retrieves a mailbox from your Woodpecker account. |
| [List Mailboxes](actions/list-mailboxes.md) | read | Retrieves connected mailboxes from your Woodpecker account. |
| [Update Mailbox](actions/update-mailbox.md) | update | Updates a mailbox in your Woodpecker account. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Get Inbox Messages](actions/get-inbox-messages.md) | read | Retrieves inbox messages from the Woodpecker inbox. |
| [Get Prospect Responses](actions/get-prospect-responses.md) | read | Retrieves responses for a Woodpecker prospect. |
| [Reply To Message](actions/reply-to-message.md) | create | Replies to a message in the Woodpecker inbox. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Generate General Statistics Report](actions/generate-general-statistics-report.md) | create | Generates a general campaign statistics report in Woodpecker. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Get Manual Tasks](actions/get-manual-tasks.md) | read | Retrieves manual tasks from your Woodpecker account. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Woodpecker. |

