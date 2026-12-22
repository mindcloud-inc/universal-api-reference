# <img src="https://images.mindcloud.co/apps/icons/news-blur_1777903872777.png" alt="NewsBlur logo" width="28" height="28"> NewsBlur: Universal API

NewsBlur is a personal news reader for following RSS feeds, reading unread stories, saving articles, and managing feed subscriptions.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/newsBlur/latest
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.newsblur.com
- **Vendor API docs:** https://newsblur.com/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Autocomplete Feeds](actions/autocomplete-feeds.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/newsBlur/actions/autocomplete-feeds/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "term": "string"
  }
}'
```

## Actions (25)

### Favicon

| Action | Operation | Description |
| --- | --- | --- |
| [List Favicons](actions/list-favicons.md) | read | Retrieves feed favicons from NewsBlur. |

### Feed

| Action | Operation | Description |
| --- | --- | --- |
| [Add Feed](actions/add-feed.md) | create | Adds a feed to NewsBlur. |
| [Autocomplete Feeds](actions/autocomplete-feeds.md) | read | Finds feeds in NewsBlur by search phrase. |
| [List Feeds](actions/list-feeds.md) | read | Retrieves subscribed feeds from NewsBlur. |
| [Mark Feeds As Read](actions/mark-feeds-as-read.md) | update | Marks feeds as read in NewsBlur. |
| [Search Feed](actions/search-feed.md) | read | Finds a feed in NewsBlur by website or RSS address. |

### Feed Count

| Action | Operation | Description |
| --- | --- | --- |
| [Refresh Feed Counts](actions/refresh-feed-counts.md) | read | Retrieves unread feed counts from NewsBlur. |

### Feed Page

| Action | Operation | Description |
| --- | --- | --- |
| [Get Feed Page](actions/get-feed-page.md) | read | Retrieves a feed page from NewsBlur. |

### Feed Statistics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Feed Statistics](actions/get-feed-statistics.md) | read | Retrieves feed statistics from NewsBlur. |

### Feed Trainer

| Action | Operation | Description |
| --- | --- | --- |
| [List Feed Trainers](actions/list-feed-trainers.md) | read | Retrieves feed classifiers from NewsBlur. |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Add Folder](actions/add-folder.md) | create | Creates a folder in NewsBlur. |

### Read Story

| Action | Operation | Description |
| --- | --- | --- |
| [List Read Stories](actions/list-read-stories.md) | read | Retrieves read stories from NewsBlur. |

### Saved Story

| Action | Operation | Description |
| --- | --- | --- |
| [List Starred Stories](actions/list-starred-stories.md) | read | Retrieves starred stories from NewsBlur. |
| [Save Story](actions/save-story.md) | update | Saves a story in NewsBlur. |
| [Unsave Story](actions/unsave-story.md) | update | Removes a saved story from NewsBlur. |

### Saved Story Hash

| Action | Operation | Description |
| --- | --- | --- |
| [List Starred Story Hashes](actions/list-starred-story-hashes.md) | read | Retrieves starred story hashes from NewsBlur. |

### Session

| Action | Operation | Description |
| --- | --- | --- |
| [Log In](actions/log-in.md) | create | Creates a session in NewsBlur. |

### Story

| Action | Operation | Description |
| --- | --- | --- |
| [Get Feed Stories](actions/get-feed-stories.md) | read | Retrieves stories from a feed in NewsBlur. |
| [Get Original Story](actions/get-original-story.md) | read | Retrieves a story's original webpage from NewsBlur. |
| [Get River Stories](actions/get-river-stories.md) | read | Retrieves stories from multiple feeds in NewsBlur. |
| [Get Stories By Hash](actions/get-stories-by-hash.md) | read | Retrieves stories from NewsBlur by story hash. |
| [Mark Stories As Read](actions/mark-stories-as-read.md) | update | Marks stories as read in NewsBlur. |
| [Mark Story As Unread](actions/mark-story-as-unread.md) | update | Marks stories as unread in NewsBlur. |

### Story Text

| Action | Operation | Description |
| --- | --- | --- |
| [Get Original Text](actions/get-original-text.md) | read | Retrieves a story's original text from NewsBlur. |

### Unread Story Hash

| Action | Operation | Description |
| --- | --- | --- |
| [List Unread Story Hashes](actions/list-unread-story-hashes.md) | read | Retrieves unread story hashes from NewsBlur. |

