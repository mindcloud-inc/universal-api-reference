# Fluxguard: Get Account Data

Retrieves your Fluxguard account attributes.

```
POST https://connect.mindcloud.co/v2/universal/apps/fluxguard/actions/get-account-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fluxguard `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fluxguard/actions/get-account-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fluxguard/actions/get-account-data/run', {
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
      "created": 1,
      "credits": 1,
      "flags": {},
      "id": "string",
      "lastFreeCredits": 1,
      "lastTouch": 1,
      "notifyGap": 1,
      "plan": 1,
      "siteCount": 1,
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created` | number | Account creation timestamp in milliseconds. |
| `credits` | number | Remaining account credits. |
| `flags` | object | Account status flag definitions. |
| `id` | string | Fluxguard account identifier. |
| `lastFreeCredits` | number | Timestamp of the last free credits event in milliseconds. |
| `lastTouch` | number | Timestamp of the last account activity in milliseconds. |
| `notifyGap` | number | Notification gap setting. |
| `plan` | number | Plan identifier. |
| `siteCount` | number | Number of monitored sites in the account. |
| `status` | string | Current account status. |

## Native endpoint

Through the native Fluxguard API, this operation is `GET /account` (base URL `https://api.fluxguard.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-account-data.md) for the provider-specific parameters and requirements.

