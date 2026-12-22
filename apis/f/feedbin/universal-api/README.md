# <img src="https://images.mindcloud.co/apps/icons/feedbin_1776277720212.png" alt="Feedbin logo" width="28" height="28"> Feedbin: Universal API

Feedbin is an RSS reader for subscribing to feeds, reading entries, and managing unread, starred, and tagged articles.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/feedbin/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://feedbin.com
- **Vendor API docs:** https://github.com/feedbin/feedbin-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Subscriptions](actions/list-subscriptions.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/feedbin/actions/list-subscriptions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (25)

### Assets

| Action | Operation | Description |
| --- | --- | --- |
| [List Feed Icons](actions/list-feed-icons.md) | read | Retrieves feed icons for subscriptions from Feedbin. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Get Entry](actions/get-entry.md) | read | Retrieves a single entry from Feedbin. |
| [List Entries](actions/list-entries.md) | read | Retrieves a list of entries from Feedbin. |
| [List Feed Entries](actions/list-feed-entries.md) | read | Retrieves entries for a specific feed from Feedbin. |
| [List Starred Entry IDs](actions/list-starred-entry-ids.md) | read | Retrieves starred entry IDs from Feedbin. |
| [List Unread Entry IDs](actions/list-unread-entry-ids.md) | read | Retrieves unread entry IDs from Feedbin. |
| [Mark Entries Read](actions/mark-entries-read.md) | update | Marks entries as read in Feedbin. |
| [Mark Entries Unread](actions/mark-entries-unread.md) | update | Marks entries as unread in Feedbin. |
| [Star Entries](actions/star-entries.md) | update | Marks entries as starred in Feedbin. |
| [Unstar Entries](actions/unstar-entries.md) | update | Removes starred status from entries in Feedbin. |

### Queries

| Action | Operation | Description |
| --- | --- | --- |
| [Create Saved Search](actions/create-saved-search.md) | create | Creates a new saved search in Feedbin. |
| [Delete Saved Search](actions/delete-saved-search.md) | delete | Deletes an existing saved search from Feedbin. |
| [List Saved Searches](actions/list-saved-searches.md) | read | Retrieves a list of saved searches from Feedbin. |
| [Run Saved Search](actions/run-saved-search.md) | read | Retrieves saved search results from Feedbin. |
| [Update Saved Search](actions/update-saved-search.md) | update | Updates an existing saved search in Feedbin. |

### Subscriptions

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subscription](actions/create-subscription.md) | create | Creates a new subscription in Feedbin. |
| [Delete Subscription](actions/delete-subscription.md) | delete | Deletes an existing subscription from Feedbin. |
| [Get Subscription](actions/get-subscription.md) | read | Retrieves a single subscription from Feedbin. |
| [List Subscriptions](actions/list-subscriptions.md) | read | Retrieves a list of subscriptions from Feedbin. |
| [Update Subscription](actions/update-subscription.md) | update | Updates an existing subscription in Feedbin. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tagging](actions/create-tagging.md) | create | Creates a new tagging in Feedbin. |
| [Delete Tagging](actions/delete-tagging.md) | delete | Deletes an existing tagging from Feedbin. |
| [Get Tagging](actions/get-tagging.md) | read | Retrieves a single tagging from Feedbin. |
| [List Taggings](actions/list-taggings.md) | read | Retrieves a list of taggings from Feedbin. |
| [Rename Tag](actions/rename-tag.md) | update | Renames an existing tag in Feedbin. |

