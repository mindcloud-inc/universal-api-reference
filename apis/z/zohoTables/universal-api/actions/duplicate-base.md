# Zoho Tables: Duplicate Base

Creates a duplicate base in Zoho Tables.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoTables/actions/duplicate-base/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Tables `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoTables/actions/duplicate-base/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "portalId": 1,
    "workspaceId": "string",
    "baseId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoTables/actions/duplicate-base/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "portalId": 1,
      "workspaceId": "string",
      "baseId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `portalId` | number | yes |  |
| `workspaceId` | string | yes |  |
| `baseId` | string | yes |  |
| `baseName` | string | no |  |
| `baseIcon` | number | no |  |
| `baseColor` | string | no |  |
| `isDataNeeded` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "baseId": "string",
      "color": "string",
      "icon": 1,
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
| `icon` | number | Base icon code. |
| `name` | string | Base name. |

## Native endpoint

Through the native Zoho Tables API, this operation is `POST /bases` (base URL `https://tables.zoho.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/duplicate-base.md) for the provider-specific parameters and requirements.

