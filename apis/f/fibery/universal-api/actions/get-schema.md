# Fibery: Get Schema

Retrieves a schema from Fibery.

```
POST https://connect.mindcloud.co/v2/universal/apps/fibery/actions/get-schema/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fibery `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fibery/actions/get-schema/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fibery/actions/get-schema/run', {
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
| `args.withDescription` | boolean | no | Include type descriptions in the schema response. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "result": {
        "fibery/id": "string",
        "fibery/meta": {
          "fibery/rel-version": "string",
          "fibery/version": "string"
        },
        "fibery/types": [
          {
            "fibery/deleted?": true,
            "fibery/fields": [
              {
                "fibery/deleted?": true,
                "fibery/id": "string",
                "fibery/meta": {
                  "fibery/id?": true,
                  "fibery/readonly?": true,
                  "fibery/required?": true,
                  "fibery/secured?": true
                },
                "fibery/name": "Ava Chen",
                "fibery/type": "string"
              }
            ],
            "fibery/id": "string",
            "fibery/meta": {
              "fibery/domain?": true,
              "fibery/platform?": true,
              "fibery/primitive?": true,
              "fibery/secured?": true,
              "ui/color": "string"
            },
            "fibery/name": "Ava Chen"
          }
        ],
        "fibery/version": 1
      },
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `result.fibery/id` | string |  |
| `result.fibery/meta.fibery/rel-version` | string |  |
| `result.fibery/meta.fibery/version` | string |  |
| `result.fibery/types[].fibery/deleted?` | boolean |  |
| `result.fibery/types[].fibery/fields[].fibery/deleted?` | boolean |  |
| `result.fibery/types[].fibery/fields[].fibery/id` | string |  |
| `result.fibery/types[].fibery/fields[].fibery/meta.fibery/id?` | boolean |  |
| `result.fibery/types[].fibery/fields[].fibery/meta.fibery/readonly?` | boolean |  |
| `result.fibery/types[].fibery/fields[].fibery/meta.fibery/required?` | boolean |  |
| `result.fibery/types[].fibery/fields[].fibery/meta.fibery/secured?` | boolean |  |
| `result.fibery/types[].fibery/fields[].fibery/name` | string |  |
| `result.fibery/types[].fibery/fields[].fibery/type` | string |  |
| `result.fibery/types[].fibery/id` | string |  |
| `result.fibery/types[].fibery/meta.fibery/domain?` | boolean |  |
| `result.fibery/types[].fibery/meta.fibery/platform?` | boolean |  |
| `result.fibery/types[].fibery/meta.fibery/primitive?` | boolean |  |
| `result.fibery/types[].fibery/meta.fibery/secured?` | boolean |  |
| `result.fibery/types[].fibery/meta.ui/color` | string |  |
| `result.fibery/types[].fibery/name` | string |  |
| `result.fibery/version` | number |  |
| `success` | boolean |  |

## Native endpoint

Through the native Fibery API, this operation is `POST /commands` (base URL `https://{{credentials.account}}.fibery.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-schema.md) for the provider-specific parameters and requirements.

