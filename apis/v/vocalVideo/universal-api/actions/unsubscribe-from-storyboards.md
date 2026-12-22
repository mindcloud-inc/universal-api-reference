# Vocal Video: Unsubscribe from Storyboards

Deletes a storyboard webhook subscription from Vocal Video.

```
POST https://connect.mindcloud.co/v2/universal/apps/vocalVideo/actions/unsubscribe-from-storyboards/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vocal Video `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vocalVideo/actions/unsubscribe-from-storyboards/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "zapId": "123"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vocalVideo/actions/unsubscribe-from-storyboards/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "zapId": "123"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `zapId` | number | yes | Callback id returned by the subscribe action. Example: `123`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `success` | boolean | Whether the unsubscribe request completed successfully. |

## Native endpoint

Through the native Vocal Video API, this operation is `DELETE /storyboards/unsubscribe` (base URL `https://vocalvideo.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/unsubscribe-from-storyboards.md) for the provider-specific parameters and requirements.

