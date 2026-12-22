# Strategypoint: Check Favorite

Checks favorites in Strategypoint.

```
POST https://connect.mindcloud.co/v2/universal/apps/strategypoint/actions/check-favorite/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Strategypoint `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/strategypoint/actions/check-favorite/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "object": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/strategypoint/actions/check-favorite/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "object": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `layoutId` | number | no | The layout identifier to check. |
| `object` | string | yes | The object type to check for a favorite entry. |
| `objectId` | number | no | The object identifier to check. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "favorite": true,
      "object": "string",
      "objectId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `favorite` | boolean | Whether the target is marked as a favorite. |
| `object` | string | The related object type. |
| `objectId` | number | The related object identifier. |

## Native endpoint

Through the native Strategypoint API, this operation is `GET /favorites` (base URL `https://app.clearpointstrategy.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-favorite.md) for the provider-specific parameters and requirements.

