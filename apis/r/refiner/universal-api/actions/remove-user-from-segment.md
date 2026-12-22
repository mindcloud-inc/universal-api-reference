# Refiner: Remove User from Segment

Removes a user from a manual segment in Refiner.

```
POST https://connect.mindcloud.co/v2/universal/apps/refiner/actions/remove-user-from-segment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Refiner `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/refiner/actions/remove-user-from-segment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "segmentUuid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/refiner/actions/remove-user-from-segment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "segmentUuid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | no | Identify the user by your own user ID. |
| `email` | string | no | Identify the user by email address. |
| `segmentUuid` | string | yes | The manual segment UUID to remove the user from. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contactUuid": "string",
      "message": "string",
      "segmentUid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contactUuid` | string |  |
| `message` | string |  |
| `segmentUid` | string |  |

## Native endpoint

Through the native Refiner API, this operation is `DELETE /sync-segment` (base URL `https://api.refiner.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/remove-user-from-segment.md) for the provider-specific parameters and requirements.

