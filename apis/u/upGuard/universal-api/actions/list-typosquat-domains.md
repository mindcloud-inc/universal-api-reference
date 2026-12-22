# UpGuard: List Typosquat Domains

Retrieves typosquat domains from your UpGuard account.

```
POST https://connect.mindcloud.co/v2/universal/apps/upGuard/actions/list-typosquat-domains/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a UpGuard `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/upGuard/actions/list-typosquat-domains/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/upGuard/actions/list-typosquat-domains/run', {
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
      "domains": [
        {
          "addedAt": "string",
          "domain": "string",
          "lastScannedAt": "string",
          "numRegistered": 1,
          "numUnregistered": 1,
          "primaryDomain": true
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `domains[].addedAt` | string |  |
| `domains[].domain` | string |  |
| `domains[].lastScannedAt` | string |  |
| `domains[].numRegistered` | number |  |
| `domains[].numUnregistered` | number |  |
| `domains[].primaryDomain` | boolean |  |

## Native endpoint

Through the native UpGuard API, this operation is `GET /typosquat` (base URL `https://cyber-risk.upguard.com/api/public`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-typosquat-domains.md) for the provider-specific parameters and requirements.

