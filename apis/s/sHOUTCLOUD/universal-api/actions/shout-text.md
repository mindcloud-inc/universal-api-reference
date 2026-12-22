# SHOUTCLOUD: Shout Text



```
POST https://connect.mindcloud.co/v2/universal/apps/sHOUTCLOUD/actions/shout-text/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SHOUTCLOUD `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sHOUTCLOUD/actions/shout-text/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "INPUT": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sHOUTCLOUD/actions/shout-text/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "INPUT": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `INPUT` | string | yes | Text to transform. The original SHOUTCLOUD contract requires this exact uppercase JSON body key. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "OUTPUT": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `OUTPUT` | string | Uppercase transformed text returned under the exact original SHOUTCLOUD response key. |

## Native endpoint

Through the native SHOUTCLOUD API, this operation is `POST /V1/SHOUT` (base URL `http://API.SHOUTCLOUD.IO`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/shout-text.md) for the provider-specific parameters and requirements.

