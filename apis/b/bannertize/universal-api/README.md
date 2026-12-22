# <img src="https://images.mindcloud.co/apps/icons/bannertize_1782739349166.png" alt="Bannertize logo" width="28" height="28"> Bannertize: Universal API

Generate and retrieve banner images, templates, and set renders from Bannertize.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bannertize/latest
- **Category:** Marketing
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://bannertize.com
- **Vendor API docs:** https://docs.bannertize.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bannertize/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Collections

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Images via Set](actions/generate-images-via-set.md) | create | Creates multiple images from a set in Bannertize. |
| [Retrieve Set](actions/retrieve-set.md) | read | Retrieves a generated set instance from Bannertize. |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves current account credits and usage from Bannertize. |

### Creative Assets

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Image](actions/generate-image.md) | create | Creates a new image from a template in Bannertize. |
| [Retrieve Image](actions/retrieve-image.md) | read | Retrieves a generated image and render status from Bannertize. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Get Template](actions/get-template.md) | read | Retrieves a template and its modifications from Bannertize. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Bannertize. |

