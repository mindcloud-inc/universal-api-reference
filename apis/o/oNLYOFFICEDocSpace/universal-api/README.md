# <img src="https://images.mindcloud.co/apps/icons/images-7_1775150492795.png" alt="ONLYOFFICE DocSpace logo" width="28" height="28"> ONLYOFFICE DocSpace: Universal API

Store, manage, and collaborate on documents in customizable rooms

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/oNLYOFFICEDocSpace/latest
- **Category:** Content & Files / Storage
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.onlyoffice.com/docspace.aspx
- **Vendor API docs:** https://api.onlyoffice.com/docspace/api-backend/usage-api/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get My Profile](actions/get-my-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oNLYOFFICEDocSpace/actions/get-my-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (6)

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Get File Settings](actions/get-file-settings.md) | read | Retrieves file settings from ONLYOFFICE DocSpace. |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Get My Documents Section](actions/get-my-documents-section.md) | read | Retrieves your My Documents section from ONLYOFFICE DocSpace. |

### Portal

| Action | Operation | Description |
| --- | --- | --- |
| [Get Portal Capabilities](actions/get-portal-capabilities.md) | read | Retrieves portal capabilities from ONLYOFFICE DocSpace. |
| [Get Portal Information](actions/get-portal-information.md) | read | Retrieves portal information from ONLYOFFICE DocSpace. |
| [Get Portal Settings](actions/get-portal-settings.md) | read | Retrieves portal settings from ONLYOFFICE DocSpace. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get My Profile](actions/get-my-profile.md) | read | Retrieves your profile from ONLYOFFICE DocSpace. |

