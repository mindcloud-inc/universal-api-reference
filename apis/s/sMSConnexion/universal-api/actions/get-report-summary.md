# SMS Connexion: Get Report Summary

Retrieves summary reports by dimension from SMS Connexion.

```
POST https://connect.mindcloud.co/v2/universal/apps/sMSConnexion/actions/get-report-summary/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SMS Connexion `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMSConnexion/actions/get-report-summary/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dimension": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sMSConnexion/actions/get-report-summary/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dimension": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dimension` | string | yes | Summary dimension. Accepted values: source, channel, country, traffic, delivery. |
| `period` | string | no | Reporting period (YYYY-MM or YYYY). |
| `startDate` | string | no | Start date in YYYY-MM-DD. |
| `endDate` | string | no | End date in YYYY-MM-DD. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "alerts": {},
      "api": {},
      "campaigns": {},
      "costParts": 1,
      "data": {},
      "parts": 1,
      "phoneNumbers": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `alerts` | object |  |
| `api` | object |  |
| `campaigns` | object |  |
| `costParts` | number |  |
| `data` | object |  |
| `parts` | number |  |
| `phoneNumbers` | number |  |

## Native endpoint

Through the native SMS Connexion API, this operation is `GET /reports/summary/:dimension` (base URL `https://api.sms.cx`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-report-summary.md) for the provider-specific parameters and requirements.

