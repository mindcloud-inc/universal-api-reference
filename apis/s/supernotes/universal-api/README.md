# <img src="https://images.mindcloud.co/apps/icons/supernotes_1776358088184.png" alt="Supernotes logo" width="28" height="28"> Supernotes: Universal API

Collaborative note-taking app built around digital notecards for ideas, records, tasks, and lists.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/supernotes/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://supernotes.app
- **Vendor API docs:** https://developer.supernotes.app/api-reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check Auth](actions/check-auth.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/supernotes/actions/check-auth/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Access Token

| Action | Operation | Description |
| --- | --- | --- |
| [Check If Fresh Access Token](actions/check-if-fresh-access-token.md) | read | Checks whether your Supernotes access token is fresh. |

### Announcement

| Action | Operation | Description |
| --- | --- | --- |
| [Get Announcements](actions/get-announcements.md) | read |  |

### Api

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Version Meta](actions/get-api-version-meta.md) | read | Retrieves version metadata from the Supernotes API. |

### Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [Get User API Keys](actions/get-user-api-keys.md) | read | Retrieves your API keys from Supernotes. |

### Card

| Action | Operation | Description |
| --- | --- | --- |
| [Find Card By Share Code](actions/find-card-by-share-code.md) | read | Retrieves a Supernotes card by share code. |
| [Get Card](actions/get-card.md) | read | Retrieves a specific card from Supernotes. |
| [Get Deleted Cards](actions/get-deleted-cards.md) | read | Retrieves your deleted card IDs from Supernotes. |
| [Get Selected Cards](actions/get-selected-cards.md) | read | Retrieves selected Supernotes cards using filters and ordering criteria. |

### Collection

| Action | Operation | Description |
| --- | --- | --- |
| [Get Collection](actions/get-collection.md) | read | Retrieves a specific collection from Supernotes. |
| [Get Collections](actions/get-collections.md) | read | Retrieves your saved collections from Supernotes. |
| [Get Deleted Collections](actions/get-deleted-collections.md) | read | Retrieves your deleted collection IDs from Supernotes. |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Comments](actions/get-comments.md) | read | Retrieves comments for a Supernotes card. |

### Credit

| Action | Operation | Description |
| --- | --- | --- |
| [Get Synth Credits](actions/get-synth-credits.md) | read | Retrieves your synthetic credits from Supernotes. |

### Email

| Action | Operation | Description |
| --- | --- | --- |
| [Get Email](actions/get-email.md) | read | Retrieves an email address from Supernotes. |
| [Get User Email Addresses](actions/get-user-email-addresses.md) | read | Retrieves your email addresses from Supernotes. |
| [Get User Sending Email](actions/get-user-sending-email.md) | read | Retrieves your sending email key from Supernotes. |

### Member

| Action | Operation | Description |
| --- | --- | --- |
| [Get Members](actions/get-members.md) | read | Retrieves members for a Supernotes card. |

### Pin

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pins](actions/get-pins.md) | read | Retrieves your pinned cards from Supernotes. |

### Share Code

| Action | Operation | Description |
| --- | --- | --- |
| [Get Share Codes For Card](actions/get-share-codes-for-card.md) | read | Retrieves share codes for a Supernotes card. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Get Users Tags](actions/get-users-tags.md) | read | Retrieves your saved tags from Supernotes. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Templates](actions/get-all-templates.md) | read | Retrieves all of your Supernotes templates. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the authenticated user from Supernotes. |
| [Get Friends](actions/get-friends.md) | read | Retrieves your current friends list from Supernotes. |
| [Get Incoming Requests](actions/get-incoming-requests.md) | read | Retrieves incoming friend requests from Supernotes. |
| [Get Outgoing Requests](actions/get-outgoing-requests.md) | read | Retrieves outgoing friend requests from Supernotes. |

### User Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User Profile](actions/get-current-user-profile.md) | read | Retrieves the authenticated user profile from Supernotes. |
| [Get Known Owner Profiles](actions/get-known-owner-profiles.md) | read | Retrieves known card owner profiles from Supernotes. |
| [Get Other User Profile](actions/get-other-user-profile.md) | read | Retrieves another user profile from Supernotes. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Check Auth](actions/check-auth.md) | read | Checks your Supernotes API token and returns the user ID. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Webhooks](actions/get-user-webhooks.md) | read | Retrieves your configured webhooks from Supernotes. |

