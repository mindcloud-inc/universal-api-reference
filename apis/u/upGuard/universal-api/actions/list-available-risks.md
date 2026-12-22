# UpGuard: List Available Risks

Retrieves available risk definitions from the UpGuard platform.

```
POST https://connect.mindcloud.co/v2/universal/apps/upGuard/actions/list-available-risks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a UpGuard `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/upGuard/actions/list-available-risks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/upGuard/actions/list-available-risks/run', {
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
      "category": "string",
      "description": "string",
      "finding": "string",
      "generic": true,
      "group": "string",
      "id": "string",
      "remediation": "string",
      "risk": "string",
      "riskDetails": "string",
      "riskSubtype": "string",
      "riskType": "string",
      "severity": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string |  |
| `description` | string |  |
| `finding` | string |  |
| `generic` | boolean |  |
| `group` | string |  |
| `id` | string |  |
| `remediation` | string |  |
| `risk` | string |  |
| `riskDetails` | string |  |
| `riskSubtype` | string |  |
| `riskType` | string |  |
| `severity` | string |  |

## Native endpoint

Through the native UpGuard API, this operation is `GET /available_risks/v2` (base URL `https://cyber-risk.upguard.com/api/public`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-available-risks.md) for the provider-specific parameters and requirements.

