# <img src="https://images.mindcloud.co/apps/icons/dynamic-mockups_1775154113704.jpeg" alt="Dynamic Mockups logo" width="28" height="28"> Dynamic Mockups: Universal API

Dynamic Mockups generates product mockups and print assets from templates and PSD files via API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dynamicMockups/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://dynamicmockups.com
- **Vendor API docs:** https://docs.dynamicmockups.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Collections](actions/list-collections.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dynamicMockups/actions/list-collections/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (11)

### Assets

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bulk Renders](actions/create-bulk-renders.md) | create | Creates bulk renders from a Dynamic Mockups collection. |
| [Create Mockup Render](actions/create-mockup-render.md) | create | Creates a mockup render in Dynamic Mockups. |
| [Delete PSD File](actions/delete-psd-file.md) | delete | Deletes a PSD file from Dynamic Mockups. |
| [Export Print Files](actions/export-print-files.md) | create | Exports print files from a Dynamic Mockups mockup. |
| [Get Mockup](actions/get-mockup.md) | read | Retrieves a mockup from Dynamic Mockups by UUID. |
| [List Mockups](actions/list-mockups.md) | read | Retrieves your mockups from Dynamic Mockups. |
| [Render Multiple Mockups](actions/render-multiple-mockups.md) | create | Creates multiple mockup renders in Dynamic Mockups. |
| [Upload PSD File](actions/upload-psd-file.md) | create | Uploads a PSD file to Dynamic Mockups. |

### Catalogs

| Action | Operation | Description |
| --- | --- | --- |
| [List Catalogs](actions/list-catalogs.md) | read | Retrieves your catalogs from Dynamic Mockups. |

### Collections

| Action | Operation | Description |
| --- | --- | --- |
| [Create Collection](actions/create-collection.md) | create | Creates a new collection in Dynamic Mockups. |
| [List Collections](actions/list-collections.md) | read | Retrieves your collections from Dynamic Mockups. |

