# SMS Connexion: Get Bulk Number Lookup XLSX Export

Retrieves a bulk lookup export from SMS Connexion as XLSX.

```
POST https://connect.mindcloud.co/v2/universal/apps/sMSConnexion/actions/get-bulk-number-lookup-xlsx-export/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SMS Connexion `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMSConnexion/actions/get-bulk-number-lookup-xlsx-export/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "lookupBulkId": "2fb73a52-38f8-4b45-ae4d-66de84d5e48e"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sMSConnexion/actions/get-bulk-number-lookup-xlsx-export/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "lookupBulkId": "2fb73a52-38f8-4b45-ae4d-66de84d5e48e"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `lookupBulkId` | string | yes | Bulk lookup UUID. Example: `2fb73a52-38f8-4b45-ae4d-66de84d5e48e`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native SMS Connexion API returns.

## Native endpoint

Through the native SMS Connexion API, this operation is `GET /numbers/lookup/lookupBulkId/:lookupBulkId/xlsx` (base URL `https://api.sms.cx`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-bulk-number-lookup-xlsx-export.md) for the provider-specific parameters and requirements.

