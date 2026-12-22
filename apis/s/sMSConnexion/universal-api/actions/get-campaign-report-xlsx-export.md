# SMS Connexion: Get Campaign Report XLSX Export

Retrieves a campaign report export from SMS Connexion as XLSX.

```
POST https://connect.mindcloud.co/v2/universal/apps/sMSConnexion/actions/get-campaign-report-xlsx-export/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SMS Connexion `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMSConnexion/actions/get-campaign-report-xlsx-export/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaignId": "cbf5c28e-2db9-4f7c-9d1d-7e4a64dfec9a"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sMSConnexion/actions/get-campaign-report-xlsx-export/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "campaignId": "cbf5c28e-2db9-4f7c-9d1d-7e4a64dfec9a"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `campaignId` | string | yes | Campaign UUID from report campaigns endpoints. Example: `cbf5c28e-2db9-4f7c-9d1d-7e4a64dfec9a`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native SMS Connexion API returns.

## Native endpoint

Through the native SMS Connexion API, this operation is `GET /reports/campaigns/:campaignId/xlsx` (base URL `https://api.sms.cx`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-campaign-report-xlsx-export.md) for the provider-specific parameters and requirements.

