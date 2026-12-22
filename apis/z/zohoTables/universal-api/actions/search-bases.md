# Zoho Tables: Search Bases

Finds bases in Zoho Tables by search string.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoTables/actions/search-bases/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Tables `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoTables/actions/search-bases/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "searchString": "string",
    "portalId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoTables/actions/search-bases/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "searchString": "string",
      "portalId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `searchString` | string | yes |  |
| `portalId` | number | yes |  |
| `workspaceId` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "baseId": "string",
      "color": "string",
      "createdBy": "string",
      "createdByMailId": "string",
      "createdTime": 1,
      "icon": 1,
      "lastModifiedBy": "string",
      "lastModifiedByMailId": "string",
      "lastModifiedTime": 1,
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `baseId` | string | Zoho base identifier. |
| `color` | string | Base color token. |
| `createdBy` | string | Base creator name. |
| `createdByMailId` | string | Base creator email. |
| `createdTime` | number | Base creation timestamp. |
| `icon` | number | Base icon code. |
| `lastModifiedBy` | string | Last modifier name. |
| `lastModifiedByMailId` | string | Last modifier email. |
| `lastModifiedTime` | number | Base last modified timestamp. |
| `name` | string | Base name. |

## Native endpoint

Through the native Zoho Tables API, this operation is `GET /searchBases` (base URL `https://tables.zoho.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-bases.md) for the provider-specific parameters and requirements.

