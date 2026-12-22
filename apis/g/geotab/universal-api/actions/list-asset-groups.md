# Geotab: List Asset Groups



```
POST https://connect.mindcloud.co/v2/universal/apps/geotab/actions/list-asset-groups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Geotab `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/geotab/actions/list-asset-groups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/geotab/actions/list-asset-groups/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `search` | object | no | Optional asset group search criteria. |
| `search.id` | string | no | Return the asset group with this ID. |
| `search.name` | string | no | Search asset groups by name. Use % as a wildcard. |
| `search.reference` | string | no | Search asset groups by reference. Use % as a wildcard. |
| `search.includeAllTrees` | boolean | no | Include security and private-user group trees in addition to company groups. |
| `resultsLimit` | number | no |  |
| `sort` | object | no |  |
| `propertySelector` | object | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "color": {
        "a": 1,
        "b": 1,
        "g": 1,
        "r": 1
      },
      "comments": "string",
      "id": "string",
      "isGlobalReportingGroup": true,
      "name": "Ava Chen",
      "reference": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `color.a` | number |  |
| `color.b` | number |  |
| `color.g` | number |  |
| `color.r` | number |  |
| `comments` | string |  |
| `id` | string |  |
| `isGlobalReportingGroup` | boolean |  |
| `name` | string |  |
| `reference` | string |  |

## Native endpoint

Through the native Geotab API, this operation is `POST` (base URL `https://{{credentials.server}}/apiv1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-asset-groups.md) for the provider-specific parameters and requirements.

