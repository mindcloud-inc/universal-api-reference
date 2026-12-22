# VAT Comply: List Countries

Retrieves a list of countries from VAT Comply.

```
POST https://connect.mindcloud.co/v2/universal/apps/vATComply/actions/list-countries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a VAT Comply `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vATComply/actions/list-countries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vATComply/actions/list-countries/run', {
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
| `search` | string | no | Filter countries by a search string. |
| `region` | string | no | Filter countries by region. |
| `subregion` | string | no | Filter countries by subregion. |
| `currency` | string | no | Filter countries by currency code. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "capital": "string",
      "currency": "string",
      "emoji": "string",
      "iso2": "string",
      "iso3": "string",
      "latitude": 1,
      "longitude": 1,
      "name": "Ava Chen",
      "numeric_code": 1,
      "phone_code": "string",
      "region": "string",
      "subregion": "string",
      "tld": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `capital` | string |  |
| `currency` | string |  |
| `emoji` | string |  |
| `iso2` | string |  |
| `iso3` | string |  |
| `latitude` | number |  |
| `longitude` | number |  |
| `name` | string |  |
| `numeric_code` | number |  |
| `phone_code` | string |  |
| `region` | string |  |
| `subregion` | string |  |
| `tld` | string |  |

## Native endpoint

Through the native VAT Comply API, this operation is `GET /countries` (base URL `https://api.vatcomply.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-countries.md) for the provider-specific parameters and requirements.

