# companydata.dk: Get Account

Retrieves API key account details from companydata.dk.

```
POST https://connect.mindcloud.co/v2/universal/apps/companydatadk/actions/get-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a companydata.dk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/companydatadk/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/companydatadk/actions/get-account/run', {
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
      "createdAt": "2026-05-07T12:00:00.000Z",
      "keyPrefix": "string",
      "name": "Ava Chen",
      "permissions": [
        "string"
      ],
      "rateLimit": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date | When the current API key was created |
| `keyPrefix` | string | Masked prefix of the current API key |
| `name` | string | Display name of the current API key |
| `permissions` | array<string> | Permissions granted to the current API key |
| `rateLimit` | object | Current per-minute and per-month rate limits |

## Native endpoint

Through the native companydata.dk API, this operation is `GET /v1/account` (base URL `https://api.companydata.dk`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-account.md) for the provider-specific parameters and requirements.

