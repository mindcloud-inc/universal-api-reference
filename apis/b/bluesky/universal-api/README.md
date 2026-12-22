# <img src="https://images.mindcloud.co/apps/icons/bluesky_1775589522313.png" alt="Bluesky logo" width="28" height="28"> Bluesky: Universal API

Read Bluesky profiles, feeds, notifications, social graph data, and account session details through the official atproto HTTP API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bluesky/latest
- **Category:** Marketing / Social Media
- **Actions:** 32
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://bsky.app
- **Vendor API docs:** https://docs.bsky.app/docs/category/http-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Session](actions/get-session.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bluesky/actions/get-session/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (32)

### Activities

| Action | Operation | Description |
| --- | --- | --- |
| [Get Actor Feeds](actions/get-actor-feeds.md) | read | Retrieves Bluesky feeds created by a specific actor. |
| [Get Author Feed](actions/get-author-feed.md) | read | Retrieves posts and reposts from a Bluesky actor. |
| [Get Feed](actions/get-feed.md) | read | Retrieves posts from a selected Bluesky feed. |
| [Get Feed Generator](actions/get-feed-generator.md) | read | Retrieves details for a Bluesky feed generator. |
| [Get Likes](actions/get-likes.md) | read | Retrieves likes for a Bluesky post by URI. |
| [Get Quotes](actions/get-quotes.md) | read | Retrieves quote posts for a specific Bluesky post. |
| [Get Suggested Feeds](actions/get-suggested-feeds.md) | read | Retrieves suggested Bluesky feeds for the current account. |
| [Get Timeline](actions/get-timeline.md) | read | Retrieves the current account's Bluesky home timeline. |
| [Search Posts](actions/search-posts.md) | read | Finds Bluesky posts matching a search query. |

### API Keys

| Action | Operation | Description |
| --- | --- | --- |
| [List App Passwords](actions/list-app-passwords.md) | read | Retrieves app passwords for the current Bluesky account. |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [Get Actor Starter Packs](actions/get-actor-starter-packs.md) | read | Retrieves Bluesky starter packs created by a specific actor. |
| [Get List](actions/get-list.md) | read | Retrieves details for a specific Bluesky list. |
| [Get List Feed](actions/get-list-feed.md) | read | Retrieves recent posts from a Bluesky list. |
| [Get Lists](actions/get-lists.md) | read | Retrieves Bluesky lists created by a specific account. |
| [Get Lists With Membership](actions/get-lists-with-membership.md) | read | Retrieves the current account's Bluesky lists with membership for a specific actor. |
| [Get Starter Pack](actions/get-starter-pack.md) | read | Retrieves details for a specific Bluesky starter pack. |

### Notifications

| Action | Operation | Description |
| --- | --- | --- |
| [Get Unread Count](actions/get-unread-count.md) | read | Retrieves the current Bluesky unread notification count. |
| [List Notifications](actions/list-notifications.md) | read | Retrieves notifications for the current Bluesky account. |

### Services

| Action | Operation | Description |
| --- | --- | --- |
| [Describe Server](actions/describe-server.md) | read | Retrieves Bluesky server capabilities and account creation requirements. |

### Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Session](actions/get-session.md) | read | Retrieves the current Bluesky session details. |

### Subscriptions

| Action | Operation | Description |
| --- | --- | --- |
| [List Activity Subscriptions](actions/list-activity-subscriptions.md) | read | Retrieves accounts the current Bluesky account subscribes to for notifications. |

### Threads

| Action | Operation | Description |
| --- | --- | --- |
| [Get Post Thread](actions/get-post-thread.md) | read | Retrieves a thread for a specific Bluesky post. |

### User Profiles

| Action | Operation | Description |
| --- | --- | --- |
| [Get Followers](actions/get-followers.md) | read | Retrieves followers for a specific Bluesky account. |
| [Get Follows](actions/get-follows.md) | read | Retrieves accounts followed by a specific Bluesky account. |
| [Get Mutes](actions/get-mutes.md) | read | Retrieves muted Bluesky accounts for the current account. |
| [Get Preferences](actions/get-preferences.md) | read | Retrieves the current account's private Bluesky preferences. |
| [Get Profile](actions/get-profile.md) | read | Retrieves a Bluesky profile by handle or DID. |
| [Get Reposted By](actions/get-reposted-by.md) | read | Retrieves accounts that reposted a specific Bluesky post. |
| [Get Suggested Follows By Actor](actions/get-suggested-follows-by-actor.md) | read | Retrieves Bluesky follow suggestions similar to a specific actor. |
| [Get Suggestions](actions/get-suggestions.md) | read | Retrieves suggested Bluesky accounts to follow. |
| [Search Actors](actions/search-actors.md) | read | Finds Bluesky profiles matching a search query. |
| [Search Actors Typeahead](actions/search-actors-typeahead.md) | read | Finds Bluesky profile suggestions by search prefix. |

