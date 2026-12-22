# Mallabe: Get Website Status

Retrieves website status details from Mallabe.

```
POST https://connect.mindcloud.co/v2/universal/apps/mallabe/actions/get-website-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mallabe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mallabe/actions/get-website-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "website": "string",
    "method": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mallabe/actions/get-website-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "website": "string",
      "method": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `website` | string | yes | Website URL to check. |
| `method` | string | yes | HTTP method to use for the website check. |
| `webhookUrl` | string | no | Webhook URL for asynchronous callbacks. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "alive": true,
      "checkDate": "2026-05-07T12:00:00.000Z",
      "timeTook": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `alive` | boolean |  |
| `checkDate` | date |  |
| `timeTook` | number |  |

## Native endpoint

Through the native Mallabe API, this operation is `POST /websites/status` (base URL `https://mallabe.p.rapidapi.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-website-status.md) for the provider-specific parameters and requirements.

