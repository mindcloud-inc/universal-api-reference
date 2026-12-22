# <img src="https://images.mindcloud.co/apps/icons/hacker-news-icon_1775745332900.png" alt="Hacker News logo" width="28" height="28"> Hacker News: Universal API

Read Hacker News stories, comments, users, and live update feeds from the public Hacker News API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/hackerNews/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 50
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://news.ycombinator.com/
- **Vendor API docs:** https://github.com/HackerNews/API

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Max Item ID](actions/get-max-item-id.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hackerNews/actions/get-max-item-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (50)

### Ask Story

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ask Story](actions/get-ask-story.md) | read | Retrieves an Ask HN story from Hacker News. |

### Ask Story Id

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ask Story ID By Rank](actions/get-ask-story-id-by-rank.md) | read | Retrieves an Ask HN story ID from Hacker News by rank. |

### Ask Story Ids

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ask Story IDs](actions/get-ask-story-ids.md) | read | Retrieves Ask HN story IDs from Hacker News. |

### Best Story Id

| Action | Operation | Description |
| --- | --- | --- |
| [Get Best Story ID By Rank](actions/get-best-story-id-by-rank.md) | read | Retrieves a best story ID from Hacker News by rank. |

### Best Story Ids

| Action | Operation | Description |
| --- | --- | --- |
| [Get Best Story IDs](actions/get-best-story-ids.md) | read | Retrieves best story IDs from Hacker News. |

### Child Item Id

| Action | Operation | Description |
| --- | --- | --- |
| [Get Item Child ID By Index](actions/get-item-child-id-by-index.md) | read | Retrieves an item child ID from Hacker News by index. |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Comment](actions/get-comment.md) | read | Retrieves a comment from Hacker News. |

### Item Author

| Action | Operation | Description |
| --- | --- | --- |
| [Get Item Author](actions/get-item-author.md) | read | Retrieves an item author from Hacker News. |

### Item Child Ids

| Action | Operation | Description |
| --- | --- | --- |
| [Get Item Child IDs](actions/get-item-child-ids.md) | read | Retrieves an item's child IDs from Hacker News. |

### Item Dead Flag

| Action | Operation | Description |
| --- | --- | --- |
| [Get Item Dead Flag](actions/get-item-dead-flag.md) | read | Retrieves an item dead flag from Hacker News. |

### Item Deleted Flag

| Action | Operation | Description |
| --- | --- | --- |
| [Get Item Deleted Flag](actions/get-item-deleted-flag.md) | read | Retrieves an item deleted flag from Hacker News. |

### Item Descendant Count

| Action | Operation | Description |
| --- | --- | --- |
| [Get Item Descendant Count](actions/get-item-descendant-count.md) | read | Retrieves an item descendant count from Hacker News. |

### Item Id

| Action | Operation | Description |
| --- | --- | --- |
| [Get Item ID](actions/get-item-id.md) | read | Retrieves an item ID from Hacker News. |

### Item Score

| Action | Operation | Description |
| --- | --- | --- |
| [Get Item Score](actions/get-item-score.md) | read | Retrieves an item score from Hacker News. |

### Item Text

| Action | Operation | Description |
| --- | --- | --- |
| [Get Item Text](actions/get-item-text.md) | read | Retrieves an item text body from Hacker News. |

### Item Time

| Action | Operation | Description |
| --- | --- | --- |
| [Get Item Time](actions/get-item-time.md) | read | Retrieves an item timestamp from Hacker News. |

### Item Title

| Action | Operation | Description |
| --- | --- | --- |
| [Get Item Title](actions/get-item-title.md) | read | Retrieves an item title from Hacker News. |

### Item Type

| Action | Operation | Description |
| --- | --- | --- |
| [Get Item Type](actions/get-item-type.md) | read | Retrieves an item type from Hacker News. |

### Item Url

| Action | Operation | Description |
| --- | --- | --- |
| [Get Item URL](actions/get-item-url.md) | read | Retrieves an item URL from Hacker News. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Get Item](actions/get-item.md) | read | Retrieves an item from Hacker News. |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Get Job](actions/get-job.md) | read | Retrieves a job post from Hacker News. |

### Job Story Id

| Action | Operation | Description |
| --- | --- | --- |
| [Get Job Story ID By Rank](actions/get-job-story-id-by-rank.md) | read | Retrieves a job story ID from Hacker News by rank. |

### Job Story Ids

| Action | Operation | Description |
| --- | --- | --- |
| [Get Job Story IDs](actions/get-job-story-ids.md) | read | Retrieves job story IDs from Hacker News. |

### Max Item Id

| Action | Operation | Description |
| --- | --- | --- |
| [Get Max Item ID](actions/get-max-item-id.md) | read | Retrieves the maximum item ID from Hacker News. |

### New Story Id

| Action | Operation | Description |
| --- | --- | --- |
| [Get New Story ID By Rank](actions/get-new-story-id-by-rank.md) | read | Retrieves a new story ID from Hacker News by rank. |

### New Story Ids

| Action | Operation | Description |
| --- | --- | --- |
| [Get New Story IDs](actions/get-new-story-ids.md) | read | Retrieves new story IDs from Hacker News. |

### Parent Item Id

| Action | Operation | Description |
| --- | --- | --- |
| [Get Item Parent](actions/get-item-parent.md) | read | Retrieves an item parent ID from Hacker News. |

### Poll

| Action | Operation | Description |
| --- | --- | --- |
| [Get Poll](actions/get-poll.md) | read | Retrieves a poll from Hacker News. |

### Poll Id

| Action | Operation | Description |
| --- | --- | --- |
| [Get Item Poll ID](actions/get-item-poll-id.md) | read | Retrieves an item poll ID from Hacker News. |

### Poll Option

| Action | Operation | Description |
| --- | --- | --- |
| [Get Poll Option](actions/get-poll-option.md) | read | Retrieves a poll option from Hacker News. |

### Poll Option Id

| Action | Operation | Description |
| --- | --- | --- |
| [Get Poll Option ID By Index](actions/get-poll-option-id-by-index.md) | read | Retrieves a poll option ID from Hacker News by index. |

### Poll Option Ids

| Action | Operation | Description |
| --- | --- | --- |
| [Get Poll Option IDs](actions/get-poll-option-ids.md) | read | Retrieves a poll's option IDs from Hacker News. |

### Show Story

| Action | Operation | Description |
| --- | --- | --- |
| [Get Show Story](actions/get-show-story.md) | read | Retrieves a Show HN story from Hacker News. |

### Show Story Id

| Action | Operation | Description |
| --- | --- | --- |
| [Get Show Story ID By Rank](actions/get-show-story-id-by-rank.md) | read | Retrieves a Show HN story ID from Hacker News by rank. |

### Show Story Ids

| Action | Operation | Description |
| --- | --- | --- |
| [Get Show Story IDs](actions/get-show-story-ids.md) | read | Retrieves Show HN story IDs from Hacker News. |

### Story

| Action | Operation | Description |
| --- | --- | --- |
| [Get Story](actions/get-story.md) | read | Retrieves a story from Hacker News. |

### Top Story Id

| Action | Operation | Description |
| --- | --- | --- |
| [Get Top Story ID By Rank](actions/get-top-story-id-by-rank.md) | read | Retrieves a top story ID from Hacker News by rank. |

### Top Story Ids

| Action | Operation | Description |
| --- | --- | --- |
| [Get Top Story IDs](actions/get-top-story-ids.md) | read | Retrieves top story IDs from Hacker News. |

### Update Feed

| Action | Operation | Description |
| --- | --- | --- |
| [Get Updates](actions/get-updates.md) | read | Retrieves item and profile updates from Hacker News. |

### Updated Item Id

| Action | Operation | Description |
| --- | --- | --- |
| [Get Updated Item ID By Index](actions/get-updated-item-id-by-index.md) | read | Retrieves an updated item ID from Hacker News by index. |

### Updated Item Ids

| Action | Operation | Description |
| --- | --- | --- |
| [Get Updated Item IDs](actions/get-updated-item-ids.md) | read | Retrieves updated item IDs from Hacker News. |

### Updated Profile Id

| Action | Operation | Description |
| --- | --- | --- |
| [Get Updated Profile ID By Index](actions/get-updated-profile-id-by-index.md) | read | Retrieves an updated profile ID from Hacker News by index. |

### Updated Profile Ids

| Action | Operation | Description |
| --- | --- | --- |
| [Get Updated Profile IDs](actions/get-updated-profile-ids.md) | read | Retrieves updated profile IDs from Hacker News. |

### User About

| Action | Operation | Description |
| --- | --- | --- |
| [Get User About](actions/get-user-about.md) | read | Retrieves a user's about text from Hacker News. |

### User Created

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Created](actions/get-user-created.md) | read | Retrieves a user's creation time from Hacker News. |

### User Id

| Action | Operation | Description |
| --- | --- | --- |
| [Get User ID](actions/get-user-id.md) | read | Retrieves a user ID from Hacker News. |

### User Karma

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Karma](actions/get-user-karma.md) | read | Retrieves a user's karma from Hacker News. |

### User Submission Id

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Submission ID By Index](actions/get-user-submission-id-by-index.md) | read | Retrieves a user submission ID from Hacker News by index. |

### User Submission Ids

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Submission IDs](actions/get-user-submission-ids.md) | read | Retrieves a user's submission IDs from Hacker News. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves a user from Hacker News. |

