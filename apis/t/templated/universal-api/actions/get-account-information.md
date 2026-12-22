# Templated: Get Account Information

Retrieves detailed account information from Templated.

```
POST https://connect.mindcloud.co/v2/universal/apps/templated/actions/get-account-information/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Templated `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/templated/actions/get-account-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/templated/actions/get-account-information/run', {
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
      "apiQuota": 1,
      "apiUsage": 1,
      "email": "ava@example.com",
      "name": "Ava Chen",
      "plan": "string",
      "teamName": "Ava Chen",
      "usagePercentage": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `apiQuota` | number |  |
| `apiUsage` | number |  |
| `email` | string |  |
| `name` | string |  |
| `plan` | string |  |
| `teamName` | string |  |
| `usagePercentage` | number |  |

## Native endpoint

Through the native Templated API, this operation is `GET /v1/account` (base URL `https://api.templated.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-account-information.md) for the provider-specific parameters and requirements.

