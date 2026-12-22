# SMS Connexion: List Bulk Lookup Campaigns

Retrieves bulk lookup campaigns from SMS Connexion.

```
POST https://connect.mindcloud.co/v2/universal/apps/sMSConnexion/actions/list-bulk-lookup-campaigns/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SMS Connexion `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMSConnexion/actions/list-bulk-lookup-campaigns/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sMSConnexion/actions/list-bulk-lookup-campaigns/run', {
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
      "data": [
        "string"
      ],
      "datetimeAdded": "string",
      "id": "string",
      "totalCost": 1,
      "totalPhoneNumbers": 1,
      "totalValid": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array |  |
| `datetimeAdded` | string |  |
| `id` | string |  |
| `totalCost` | number |  |
| `totalPhoneNumbers` | number |  |
| `totalValid` | number |  |

## Native endpoint

Through the native SMS Connexion API, this operation is `GET /numbers/lookup` (base URL `https://api.sms.cx`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-bulk-lookup-campaigns.md) for the provider-specific parameters and requirements.

