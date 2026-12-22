# <img src="https://images.mindcloud.co/apps/icons/imagior_1775051110437.png" alt="Imagior logo" width="28" height="28"> Imagior: Universal API

Generate images and inspect templates with Imagior

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/imagior/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://imagior.com
- **Vendor API docs:** https://docs.imagior.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Retrieve Account Details](actions/retrieve-account-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/imagior/actions/retrieve-account-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (5)

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Image](actions/generate-image.md) | create | Creates an image in Imagior from a template. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [List All Templates](actions/list-all-templates.md) | read | Retrieves templates from Imagior. |
| [List Template Elements](actions/list-template-elements.md) | read | Retrieves template elements from Imagior. |
| [List Template Elements and Their Basic Properties](actions/list-template-elements-and-their-basic-properties.md) | read | Retrieves basic template element properties from Imagior. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Account Details](actions/retrieve-account-details.md) | read | Retrieves account details from Imagior. |

