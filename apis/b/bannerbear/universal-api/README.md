# <img src="https://images.mindcloud.co/apps/icons/id-wxg1c0-e-1773433520584_1773433527107.png" alt="Bannerbear logo" width="28" height="28"> Bannerbear: Universal API

Create, manage, and automate image and video generation

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bannerbear/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 29
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.bannerbear.com/
- **Vendor API docs:** https://developers.bannerbear.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Authorize](actions/authorize.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bannerbear/actions/authorize/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (29)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Usage](actions/get-account-usage.md) | read | Retrieves account usage from Bannerbear. |

### Authentication

| Action | Operation | Description |
| --- | --- | --- |
| [Authorize](actions/authorize.md) | read | Verifies API authentication with Bannerbear. |

### Collection

| Action | Operation | Description |
| --- | --- | --- |
| [Create Collection](actions/create-collection.md) | create | Creates a new collection in Bannerbear. |
| [Get Collection](actions/get-collection.md) | read | Retrieves collection from Bannerbear. |
| [List Collections](actions/list-collections.md) | read | Retrieves collections from Bannerbear. |

### Image

| Action | Operation | Description |
| --- | --- | --- |
| [Create Image](actions/create-image.md) | create | Creates a new image in Bannerbear. |
| [Get Image](actions/get-image.md) | read | Retrieves image from Bannerbear. |
| [List Images](actions/list-images.md) | read | Retrieves images from Bannerbear. |

### Movie

| Action | Operation | Description |
| --- | --- | --- |
| [Create Movie](actions/create-movie.md) | create | Creates a new movie in Bannerbear. |
| [Get Movie](actions/get-movie.md) | read | Retrieves movie from Bannerbear. |
| [List Movies](actions/list-movies.md) | read | Retrieves movies from Bannerbear. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template](actions/create-template.md) | create | Creates a new template in Bannerbear. |
| [Delete Template](actions/delete-template.md) | delete | Deletes an existing template from Bannerbear. |
| [Duplicate Template](actions/duplicate-template.md) | create | Duplicates a template in Bannerbear. |
| [Get Template](actions/get-template.md) | read | Retrieves template from Bannerbear. |
| [Import Templates](actions/import-templates.md) | create | Imports templates into Bannerbear. |
| [List Templates](actions/list-templates.md) | read | Retrieves templates from Bannerbear. |
| [Update Template](actions/update-template.md) | update | Updates an existing template in Bannerbear. |

### Template Set

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template Set](actions/create-template-set.md) | create | Creates a new template set in Bannerbear. |
| [Get Template Set](actions/get-template-set.md) | read | Retrieves template set from Bannerbear. |
| [List Template Sets](actions/list-template-sets.md) | read | Retrieves template sets from Bannerbear. |
| [Update Template Set](actions/update-template-set.md) | update | Updates an existing template set in Bannerbear. |

### Video

| Action | Operation | Description |
| --- | --- | --- |
| [Create Video](actions/create-video.md) | create | Creates a new video in Bannerbear. |
| [Get Video](actions/get-video.md) | read | Retrieves video from Bannerbear. |
| [List Videos](actions/list-videos.md) | read | Retrieves videos from Bannerbear. |
| [Update Video](actions/update-video.md) | update | Updates an existing video in Bannerbear. |

### Video Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create Video Template](actions/create-video-template.md) | create | Creates a new video template in Bannerbear. |
| [Get Video Template](actions/get-video-template.md) | read | Retrieves video template from Bannerbear. |
| [List Video Templates](actions/list-video-templates.md) | read | Retrieves video templates from Bannerbear. |

