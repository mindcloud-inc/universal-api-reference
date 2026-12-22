# Priority: Get Country

Retrieves a country from Priority.

```
POST https://connect.mindcloud.co/v2/universal/apps/priority/actions/get-country/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Priority `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/priority/actions/get-country/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "countryName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/priority/actions/get-country/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "countryName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `countryName` | string | yes | Priority country key. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "COUNTRYCODE": "string",
      "COUNTRYCODE3": "string",
      "COUNTRYNAME": "Ava Chen",
      "EEAFLAG": "string",
      "NATIONALITY": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `COUNTRYCODE` | string |  |
| `COUNTRYCODE3` | string |  |
| `COUNTRYNAME` | string |  |
| `EEAFLAG` | string |  |
| `NATIONALITY` | string |  |

## Native endpoint

Through the native Priority API, this operation is `GET /COUNTRIES(COUNTRYNAME=':countryName')` (base URL `https://t.eu.priority-connect.online/odata/Priority/tabbtd38.ini/usdemo`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-country.md) for the provider-specific parameters and requirements.

