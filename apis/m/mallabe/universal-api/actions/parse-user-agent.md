# Mallabe: Parse User Agent

Retrieves parsed user agent details from Mallabe.

```
POST https://connect.mindcloud.co/v2/universal/apps/mallabe/actions/parse-user-agent/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mallabe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mallabe/actions/parse-user-agent/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userAgent": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mallabe/actions/parse-user-agent/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userAgent": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `userAgent` | string | yes | User agent string to parse. |
| `webhookUrl` | string | no | Webhook URL for asynchronous callbacks. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "browserEngineFamily": "string",
      "browserEngineVersion": "string",
      "browserFamily": "string",
      "browserVersion": "string",
      "deviceBrand": "string",
      "deviceModel": "string",
      "osFamily": "string",
      "osVersion": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `browserEngineFamily` | string |  |
| `browserEngineVersion` | string |  |
| `browserFamily` | string |  |
| `browserVersion` | string |  |
| `deviceBrand` | string |  |
| `deviceModel` | string |  |
| `osFamily` | string |  |
| `osVersion` | string |  |

## Native endpoint

Through the native Mallabe API, this operation is `POST /uas/parse` (base URL `https://mallabe.p.rapidapi.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/parse-user-agent.md) for the provider-specific parameters and requirements.

