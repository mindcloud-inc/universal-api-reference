# CloudContactAI: Create Client



```
POST https://connect.mindcloud.co/v2/universal/apps/cloudContactAI/actions/create-client/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CloudContactAI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudContactAI/actions/create-client/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudContactAI/actions/create-client/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "accountId": 1,
      "accountName": "Ava Chen",
      "country": "string",
      "id": 1,
      "incomingSmsCC": "string",
      "incomingSmsMainEmail": true,
      "name": "Ava Chen",
      "notifyIncomingSms": true,
      "smsLimit": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | number |  |
| `accountName` | string |  |
| `country` | string |  |
| `id` | number |  |
| `incomingSmsCC` | string |  |
| `incomingSmsMainEmail` | boolean |  |
| `name` | string |  |
| `notifyIncomingSms` | boolean |  |
| `smsLimit` | number |  |

## Native endpoint

Through the native CloudContactAI API, this operation is `POST api/clients` (base URL `https://core.cloudcontactai.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-client.md) for the provider-specific parameters and requirements.

