# UpGuard: List Active Risks

Retrieves active risks for your UpGuard account.

```
POST https://connect.mindcloud.co/v2/universal/apps/upGuard/actions/list-active-risks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a UpGuard `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/upGuard/actions/list-active-risks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/upGuard/actions/list-active-risks/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `minSeverity` | string | no | Minimum severity for the risks Default: `info`. |
| `includeMeta` | boolean | no | Include metadata for risks Default: `false`. |
| `includeSources` | boolean | no | Include sources for risks, including hostname and IP data when available Default: `false`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "risks": [
        {
          "category": "string",
          "description": "string",
          "finding": "string",
          "firstDetected": "string",
          "hostnameCount": 1,
          "hostnames": [
            "Ava Chen"
          ],
          "id": "string",
          "remediation": "string",
          "risk": "string",
          "riskSubtype": "string",
          "riskType": "string",
          "severity": "string"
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
| `risks[].category` | string |  |
| `risks[].description` | string |  |
| `risks[].finding` | string |  |
| `risks[].firstDetected` | string |  |
| `risks[].hostnameCount` | number |  |
| `risks[].hostnames[]` | string |  |
| `risks[].id` | string |  |
| `risks[].remediation` | string |  |
| `risks[].risk` | string |  |
| `risks[].riskSubtype` | string |  |
| `risks[].riskType` | string |  |
| `risks[].severity` | string |  |

## Native endpoint

Through the native UpGuard API, this operation is `GET /risks` (base URL `https://cyber-risk.upguard.com/api/public`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-active-risks.md) for the provider-specific parameters and requirements.

