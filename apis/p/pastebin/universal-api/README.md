# <img src="https://images.mindcloud.co/apps/icons/idx4b-yv7e4-logos_1777323312196.png" alt="Pastebin logo" width="28" height="28"> Pastebin: Universal API

Create, share, and manage text and code pastes

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pastebin/latest
- **Category:** Content & Files / Storage
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://pastebin.com
- **Vendor API docs:** https://pastebin.com/doc_api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User Details](actions/get-current-user-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pastebin/actions/get-current-user-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (13)

### Access Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Generate User Session Key](actions/generate-user-session-key.md) | create | Creates a Pastebin user session key. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Create Guest Paste](actions/create-guest-paste.md) | create | Creates a guest paste in Pastebin. |
| [Create Member Paste](actions/create-member-paste.md) | create | Creates a paste in Pastebin as the current user. |
| [Create Paste In Folder](actions/create-paste-in-folder.md) | create | Creates a paste in a Pastebin folder. |
| [Create Private Paste](actions/create-private-paste.md) | create | Creates a private paste in Pastebin. |
| [Delete My Paste](actions/delete-my-paste.md) | delete | Deletes a paste created by the current Pastebin user. |
| [Get My Paste Raw Content](actions/get-my-paste-raw-content.md) | read | Retrieves raw content for one of the user's Pastebin pastes. |
| [Get Raw Public Or Unlisted Paste](actions/get-raw-public-or-unlisted-paste.md) | read | Retrieves raw content for a public or unlisted Pastebin paste. |
| [Get Scraped Paste Metadata](actions/get-scraped-paste-metadata.md) | read | Retrieves metadata for a scraped Pastebin paste. |
| [Get Scraped Paste Raw Data](actions/get-scraped-paste-raw-data.md) | read | Retrieves raw data for a scraped Pastebin paste. |
| [List My Pastes](actions/list-my-pastes.md) | read | Retrieves pastes created by the current Pastebin user. |
| [List Recent Public Pastes](actions/list-recent-public-pastes.md) | read | Retrieves recent public pastes from Pastebin. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User Details](actions/get-current-user-details.md) | read | Retrieves the current Pastebin user's account details. |

