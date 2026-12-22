# <img src="https://images.mindcloud.co/apps/icons/many-reach_1774382452875.png" alt="ManyReach logo" width="28" height="28"> ManyReach: Universal API

ManyReach is a cold email outreach platform for managing prospects, campaigns, replies, and outreach automation workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/manyReach/latest
- **Category:** Marketing
- **Actions:** 63
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.manyreach.com/
- **Vendor API docs:** https://api.manyreach.com/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Mailing Lists](actions/list-mailing-lists.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/manyReach/actions/list-mailing-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (63)

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Create Campaign](actions/create-campaign.md) | create | Creates a new campaign in ManyReach. |
| [Create Campaign Copy](actions/create-campaign-copy.md) | create | Creates a copy of a campaign in ManyReach. |
| [Create Campaign Sequence](actions/create-campaign-sequence.md) | create | Creates a sequence for a campaign in ManyReach. |
| [Delete Campaign](actions/delete-campaign.md) | delete | Deletes an existing campaign from ManyReach. |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves a campaign from ManyReach. |
| [Get Campaign Statistics](actions/get-campaign-statistics.md) | read | Retrieves campaign statistics from ManyReach. |
| [List Campaign Sequences](actions/list-campaign-sequences.md) | read | Retrieves sequences for a campaign from ManyReach. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns from ManyReach. |
| [Pause Campaign](actions/pause-campaign.md) | update | Pauses a campaign in ManyReach. |
| [Remove Campaign Prospect](actions/remove-campaign-prospect.md) | delete | Deletes a prospect from a campaign in ManyReach. |
| [Start Campaign](actions/start-campaign.md) | update | Starts a campaign in ManyReach. |
| [Update Campaign](actions/update-campaign.md) | update | Updates an existing campaign in ManyReach. |

### Clientspace

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Clientspace](actions/delete-clientspace.md) | delete | Deletes an existing clientspace from ManyReach. |
| [Get Clientspace](actions/get-clientspace.md) | read | Retrieves a clientspace from ManyReach. |
| [Update Clientspace](actions/update-clientspace.md) | update | Updates an existing clientspace in ManyReach. |

### Clientspaces

| Action | Operation | Description |
| --- | --- | --- |
| [List Clientspaces](actions/list-clientspaces.md) | read | Retrieves clientspaces from ManyReach. |

### Followup

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sequence Follow-Up](actions/create-sequence-follow-up.md) | create | Creates a follow-up for a sequence in ManyReach. |
| [Delete Follow-Up](actions/delete-follow-up.md) | delete | Deletes an existing follow-up from ManyReach. |
| [Get Follow-Up](actions/get-follow-up.md) | read | Retrieves a follow-up from ManyReach. |
| [Update Follow-Up](actions/update-follow-up.md) | update | Updates an existing follow-up in ManyReach. |

### Followups

| Action | Operation | Description |
| --- | --- | --- |
| [List Sequence Follow-Ups](actions/list-sequence-follow-ups.md) | read | Retrieves follow-ups for a sequence from ManyReach. |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [Create Mailing List](actions/create-mailing-list.md) | create | Creates a new mailing list in ManyReach. |
| [Delete Mailing List](actions/delete-mailing-list.md) | delete | Deletes an existing mailing list from ManyReach. |
| [Get Mailing List](actions/get-mailing-list.md) | read | Retrieves a mailing list from ManyReach. |
| [List Mailing Lists](actions/list-mailing-lists.md) | read | Retrieves mailing lists from ManyReach. |
| [Remove List Prospect](actions/remove-list-prospect.md) | delete | Deletes a prospect from a mailing list in ManyReach. |
| [Update Mailing List](actions/update-mailing-list.md) | update | Updates an existing mailing list in ManyReach. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [List Messages](actions/list-messages.md) | read | Retrieves messages from ManyReach. |
| [List Prospect Messages](actions/list-prospect-messages.md) | read | Retrieves messages for a prospect from ManyReach. |

### Prospect

| Action | Operation | Description |
| --- | --- | --- |
| [Create Prospect](actions/create-prospect.md) | create | Creates a new prospect in ManyReach. |
| [Delete Prospect](actions/delete-prospect.md) | delete | Deletes an existing prospect from ManyReach. |
| [Get Prospect](actions/get-prospect.md) | read | Retrieves a prospect from ManyReach. |
| [Update Prospect](actions/update-prospect.md) | update | Updates an existing prospect in ManyReach. |

### Prospects

| Action | Operation | Description |
| --- | --- | --- |
| [Add Prospects in Bulk](actions/add-prospects-in-bulk.md) | create | Creates prospects in bulk in ManyReach. |
| [List Prospects](actions/list-prospects.md) | read | Retrieves prospects from ManyReach. |
| [List Tag Prospects](actions/list-tag-prospects.md) | read | Retrieves prospects for a tag from ManyReach. |

### Sender

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sender](actions/create-sender.md) | create | Creates a new sender in ManyReach. |
| [Delete Sender](actions/delete-sender.md) | delete | Deletes an existing sender from ManyReach. |
| [Get Sender](actions/get-sender.md) | read | Retrieves a sender from ManyReach. |
| [List Senders](actions/list-senders.md) | read | Retrieves senders from ManyReach. |
| [Update Sender](actions/update-sender.md) | update | Updates an existing sender in ManyReach. |

### Sender Error

| Action | Operation | Description |
| --- | --- | --- |
| [List Sender Errors](actions/list-sender-errors.md) | read | Retrieves errors for a sender from ManyReach. |

### Sequence

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Sequence](actions/delete-sequence.md) | delete | Deletes an existing sequence from ManyReach. |
| [Update Sequence](actions/update-sequence.md) | update | Updates an existing sequence in ManyReach. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a new tag in ManyReach. |
| [Delete Tag](actions/delete-tag.md) | delete | Deletes an existing tag from ManyReach. |
| [Get Tag](actions/get-tag.md) | read | Retrieves a tag from ManyReach. |
| [Update Tag](actions/update-tag.md) | update | Updates an existing tag in ManyReach. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Add Prospect Tag](actions/add-prospect-tag.md) | create | Adds a tag to a prospect in ManyReach. |
| [List Prospect Tags](actions/list-prospect-tags.md) | read | Retrieves tags for a prospect from ManyReach. |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from ManyReach. |
| [Remove Prospect Tag](actions/remove-prospect-tag.md) | delete | Deletes a tag from a prospect in ManyReach. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a new user in ManyReach. |
| [Delete User](actions/delete-user.md) | delete | Deletes an existing user from ManyReach. |
| [Get User](actions/get-user.md) | read | Retrieves a user from ManyReach. |
| [List Users](actions/list-users.md) | read | Retrieves users from ManyReach. |
| [Update User](actions/update-user.md) | update | Updates an existing user in ManyReach. |

### Whitelabel

| Action | Operation | Description |
| --- | --- | --- |
| [Update Whitelabel Settings](actions/update-whitelabel-settings.md) | update | Updates whitelabel settings in ManyReach. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workspace](actions/create-workspace.md) | create | Creates a new workspace in ManyReach. |
| [Delete Workspace](actions/delete-workspace.md) | delete | Deletes an existing workspace from ManyReach. |
| [Get Workspace](actions/get-workspace.md) | read | Retrieves a workspace from ManyReach. |
| [List Workspaces](actions/list-workspaces.md) | read | Retrieves workspaces from ManyReach. |
| [Update Workspace](actions/update-workspace.md) | update | Updates an existing workspace in ManyReach. |

