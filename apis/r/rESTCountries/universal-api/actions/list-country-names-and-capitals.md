# REST Countries: List Country Names and Capitals



```
POST https://connect.mindcloud.co/v2/universal/apps/rESTCountries/actions/list-country-names-and-capitals/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a REST Countries `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rESTCountries/actions/list-country-names-and-capitals/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rESTCountries/actions/list-country-names-and-capitals/run', {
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
      "capital": [
        "string"
      ],
      "name": {
        "common": "Ava Chen",
        "official": "Ava Chen"
      },
      "region": "string",
      "subregion": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `capital` | array<string> |  |
| `name.common` | string |  |
| `name.official` | string |  |
| `region` | string |  |
| `subregion` | string |  |

## Native endpoint

Through the native REST Countries API, this operation is `GET all?fields=name,capital,region,subregion` (base URL `https://restcountries.com/v3.1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-country-names-and-capitals.md) for the provider-specific parameters and requirements.

