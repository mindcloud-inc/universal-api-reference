# Rillion Prime Web Service: List Environment Data

List configuration data for the connected Rillion Prime environment.

```
POST https://connect.mindcloud.co/v2/universal/apps/rillionPrimeWebService/actions/list-environment-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rillion Prime Web Service `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rillionPrimeWebService/actions/list-environment-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rillionPrimeWebService/actions/list-environment-data/run', {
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
      "databaseName": "Ava Chen",
      "databaseServer": "string",
      "decimalsForNumber": "string",
      "decimalsForPrice": "string",
      "environment": "string",
      "languageID": "string",
      "systemCurrency": "string",
      "url": "https://example.com",
      "urlPaletteMobile": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `databaseName` | string |  |
| `databaseServer` | string |  |
| `decimalsForNumber` | string |  |
| `decimalsForPrice` | string |  |
| `environment` | string | Environment name. |
| `languageID` | string |  |
| `systemCurrency` | string | System currency code, e.g. USD. |
| `url` | string | Prime web client URL. |
| `urlPaletteMobile` | string |  |

## Native endpoint

Through the native Rillion Prime Web Service API, this operation is `POST` (base URL `{{credentials.baseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-environment-data.md) for the provider-specific parameters and requirements.

