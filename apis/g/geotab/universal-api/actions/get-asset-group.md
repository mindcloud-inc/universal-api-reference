# Geotab: Get Asset Group



```
POST https://connect.mindcloud.co/v2/universal/apps/geotab/actions/get-asset-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Geotab `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/geotab/actions/get-asset-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "method": "Get",
    "typeName": "Group",
    "search.id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/geotab/actions/get-asset-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "method": "Get",
      "typeName": "Group",
      "search.id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `method` | string | yes | Default: `Get`. |
| `typeName` | string | yes | Default: `Group`. |
| `search` | object | no |  |
| `search.id` | string | yes | The opaque MyGeotab Group ID. |
| `propertySelector` | object | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "children": [
        {
          "id": "string"
        }
      ],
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
| `children[].id` | string |  |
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

Through the native Geotab API, this operation is `POST` (base URL `https://{{credentials.server}}/apiv1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-asset-group.md) for the provider-specific parameters and requirements.

