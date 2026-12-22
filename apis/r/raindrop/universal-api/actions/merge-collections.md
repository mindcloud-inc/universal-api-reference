# Raindrop: Merge Collections



```
POST https://connect.mindcloud.co/v2/universal/apps/raindrop/actions/merge-collections/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Raindrop `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/raindrop/actions/merge-collections/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ids[]": [
      1
    ],
    "to": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/raindrop/actions/merge-collections/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ids[]": [1],
      "to": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ids[]` | array<number> | yes | Array of collection IDs to merge from. |
| `to` | number | yes | Collection ID to merge into. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ids": [
        1
      ],
      "modified": 1,
      "result": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ids` | array<number> |  |
| `modified` | number |  |
| `result` | boolean |  |

## Native endpoint

Through the native Raindrop API, this operation is `PUT /collections/merge` (base URL `https://api.raindrop.io/rest/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/merge-collections.md) for the provider-specific parameters and requirements.

