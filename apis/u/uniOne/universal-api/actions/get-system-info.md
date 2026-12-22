# UniOne: Get System Info

Retrieves account and usage details from UniOne.

```
POST https://connect.mindcloud.co/v2/universal/apps/uniOne/actions/get-system-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a UniOne `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uniOne/actions/get-system-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uniOne/actions/get-system-info/run', {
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
      "accounting": {
        "emailsIncluded": 1,
        "emailsSent": 1,
        "periodEnd": "string",
        "periodStart": "string",
        "validationsIncluded": 1,
        "validationsUsed": 1
      },
      "email": "ava@example.com",
      "status": "string",
      "userId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accounting.emailsIncluded` | number |  |
| `accounting.emailsSent` | number |  |
| `accounting.periodEnd` | string |  |
| `accounting.periodStart` | string |  |
| `accounting.validationsIncluded` | number |  |
| `accounting.validationsUsed` | number |  |
| `email` | string |  |
| `status` | string |  |
| `userId` | number |  |

## Native endpoint

Through the native UniOne API, this operation is `POST system/info.json` (base URL `https://api.unione.io/en/transactional/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-system-info.md) for the provider-specific parameters and requirements.

