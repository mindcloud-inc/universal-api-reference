# <img src="https://images.mindcloud.co/apps/icons/inoreader_1773681080059.png" alt="Inoreader logo" width="28" height="28"> Inoreader: Universal API

Read and manage Inoreader subscriptions, streams, tags, unread counts, and article state through the official Inoreader developer API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/inoreader/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.inoreader.com/
- **Vendor API docs:** https://www.inoreader.com/developers/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Information](actions/get-user-information.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/inoreader/actions/get-user-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (13)

### Article

| Action | Operation | Description |
| --- | --- | --- |
| [List Stream Contents](actions/list-stream-contents.md) | read | Retrieves contents from a specific Inoreader stream. |
| [List Stream Item IDs](actions/list-stream-item-ids.md) | read | Retrieves item IDs from an Inoreader stream. |
| [Mark Stream As Read](actions/mark-stream-as-read.md) | update | Marks an Inoreader stream as read. |
| [Update Article Tags](actions/update-article-tags.md) | update | Updates article tags in Inoreader. |

### Stream Preference

| Action | Operation | Description |
| --- | --- | --- |
| [List Stream Preferences](actions/list-stream-preferences.md) | read | Retrieves stream preferences from Inoreader. |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Add Feed](actions/add-feed.md) | create | Adds a new feed subscription in Inoreader. |
| [List Feeds](actions/list-feeds.md) | read | Retrieves feed subscriptions from Inoreader. |
| [Update Feed](actions/update-feed.md) | update | Updates an existing feed subscription in Inoreader. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Tag](actions/delete-tag.md) | delete | Deletes an existing tag from Inoreader. |
| [List Folders and Tags](actions/list-folders-and-tags.md) | read | Retrieves folders and tags from Inoreader. |
| [Rename Tag](actions/rename-tag.md) | update | Renames an existing tag in Inoreader. |

### Unread Count

| Action | Operation | Description |
| --- | --- | --- |
| [List Unread Counters](actions/list-unread-counters.md) | read | Retrieves unread counters from Inoreader. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Information](actions/get-user-information.md) | read | Retrieves the current user information from Inoreader. |

