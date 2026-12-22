# <img src="https://images.mindcloud.co/apps/icons/releasenotes-icon-filled-256_1774566643042.png" alt="ReleaseNotes logo" width="28" height="28"> ReleaseNotes: Universal API

Create, publish, and share product release notes and changelogs

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/releaseNotes/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://releasenotes.io
- **Vendor API docs:** https://releasenotes.elevio.help/en/categories/19331-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Latest Release](actions/get-latest-release.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/releaseNotes/actions/get-latest-release/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "11233"
  }
}'
```

## Actions (11)

### Note

| Action | Operation | Description |
| --- | --- | --- |
| [Add to Notes Feed](actions/add-to-notes-feed.md) | create | Creates a new notes feed item in ReleaseNotes. |

### Release

| Action | Operation | Description |
| --- | --- | --- |
| [Create or Update Release](actions/create-or-update-release.md) | create | Creates or updates a release in ReleaseNotes. |
| [Get Latest Release](actions/get-latest-release.md) | read | Retrieves the latest release from ReleaseNotes. |
| [Get Release](actions/get-release.md) | read | Retrieves a release from ReleaseNotes. |
| [List Releases](actions/list-releases.md) | read | Retrieves releases from ReleaseNotes. |

### Subscriber

| Action | Operation | Description |
| --- | --- | --- |
| [List Subscribers](actions/list-subscribers.md) | read | Retrieves subscribers from ReleaseNotes. |
| [Remove Subscriber](actions/remove-subscriber.md) | delete | Deletes a subscriber from ReleaseNotes. |
| [Search Subscribers](actions/search-subscribers.md) | read | Finds subscribers in ReleaseNotes by search criteria. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in ReleaseNotes. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes a webhook from ReleaseNotes. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from ReleaseNotes. |

