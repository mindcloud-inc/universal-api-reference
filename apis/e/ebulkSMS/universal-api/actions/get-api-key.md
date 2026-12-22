# EbulkSMS: Get API Key

Retrieves your EbulkSMS API key.

```
POST https://connect.mindcloud.co/v2/universal/apps/ebulkSMS/actions/get-api-key/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EbulkSMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ebulkSMS/actions/get-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "auth.password": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ebulkSMS/actions/get-api-key/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "auth.password": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `auth.password` | string | yes | Your EbulkSMS account password. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "response": {
        "apikey": "string",
        "status": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `response.apikey` | string |  |
| `response.status` | string |  |

## Native endpoint

Through the native EbulkSMS API, this operation is `POST /getapikey.json` (base URL `https://api.ebulksms.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-api-key.md) for the provider-specific parameters and requirements.

