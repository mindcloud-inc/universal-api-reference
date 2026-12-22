# LinkTwin: Get Account

Retrieves your account details from LinkTwin.

```
POST https://connect.mindcloud.co/v2/universal/apps/linkTwin/actions/get-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LinkTwin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/linkTwin/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/linkTwin/actions/get-account/run', {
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
      "currentPlan": "string",
      "email": "ava@example.com",
      "expired": "string",
      "expiryDate": {},
      "limits": {
        "alias": {
          "enabled": "string"
        },
        "clicks": 1,
        "delete": {
          "enabled": "string"
        },
        "domain": {
          "count": 1,
          "enabled": "string"
        },
        "export": {
          "enabled": "string"
        },
        "links": 1,
        "retention": 1,
        "team": {
          "count": 1,
          "enabled": "string"
        }
      },
      "settings": {
        "defaultDomain": "string",
        "timezone": "string",
        "timezoneOffset": 1
      },
      "usage": {
        "clicks": 1,
        "clicksResetDays": 1,
        "links": 1,
        "missedClicks": 1
      },
      "userId": 1,
      "verified": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currentPlan` | string |  |
| `email` | string |  |
| `expired` | string |  |
| `expiryDate` | object |  |
| `limits.alias.enabled` | string |  |
| `limits.clicks` | number |  |
| `limits.delete.enabled` | string |  |
| `limits.domain.count` | number |  |
| `limits.domain.enabled` | string |  |
| `limits.export.enabled` | string |  |
| `limits.links` | number |  |
| `limits.retention` | number |  |
| `limits.team.count` | number |  |
| `limits.team.enabled` | string |  |
| `settings.defaultDomain` | string |  |
| `settings.timezone` | string |  |
| `settings.timezoneOffset` | number |  |
| `usage.clicks` | number |  |
| `usage.clicksResetDays` | number |  |
| `usage.links` | number |  |
| `usage.missedClicks` | number |  |
| `userId` | number |  |
| `verified` | boolean |  |

## Native endpoint

Through the native LinkTwin API, this operation is `GET /account` (base URL `https://linktw.in/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-account.md) for the provider-specific parameters and requirements.

