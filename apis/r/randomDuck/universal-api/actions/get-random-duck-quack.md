# Random Duck: Get Random Duck (Quack)



```
POST https://connect.mindcloud.co/v2/universal/apps/randomDuck/actions/get-random-duck-quack/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Random Duck `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/randomDuck/actions/get-random-duck-quack/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/randomDuck/actions/get-random-duck-quack/run', {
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
| `type` | string | no | Optional media type. Use GIF or JPG. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string | Optional provider attribution message. |
| `url` | string | Duck media URL returned by random-d.uk. |

## Native endpoint

Through the native Random Duck API, this operation is `GET /quack` (base URL `https://random-d.uk/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-random-duck-quack.md) for the provider-specific parameters and requirements.

