# <img src="https://images.mindcloud.co/apps/icons/eledo_1773954481953.png" alt="Eledo logo" width="28" height="28"> Eledo: Universal API

Generate PDFs, manage templates, and store Eledo document files

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/eledo/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://eledo.online
- **Vendor API docs:** https://eledo.online/documentation/api_reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Profile](actions/get-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eledo/actions/get-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (6)

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Generate PDF](actions/generate-pdf.md) | create | Generates a PDF from a template in Eledo. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Create File](actions/create-file.md) | create | Creates a new file in Eledo. |
| [Download File](actions/download-file.md) | read | Downloads a PDF file from Eledo. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Get Template Schema](actions/get-template-schema.md) | read | Retrieves a template schema from Eledo. |
| [List Templates](actions/list-templates.md) | read | Retrieves a list of templates from Eledo. |

### User Profiles

| Action | Operation | Description |
| --- | --- | --- |
| [Get Profile](actions/get-profile.md) | read | Retrieves the user's profile from Eledo. |

