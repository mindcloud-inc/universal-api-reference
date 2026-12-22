# REST Countries: List Country Names and Flags



```
POST https://connect.mindcloud.co/v2/universal/apps/rESTCountries/actions/list-country-names-and-flags/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a REST Countries `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rESTCountries/actions/list-country-names-and-flags/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rESTCountries/actions/list-country-names-and-flags/run', {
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
      "cca2": "string",
      "cca3": "string",
      "flags": {
        "alt": "string",
        "png": "string",
        "svg": "string"
      },
      "name": {
        "common": "Ava Chen",
        "official": "Ava Chen"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cca2` | string |  |
| `cca3` | string |  |
| `flags.alt` | string |  |
| `flags.png` | string |  |
| `flags.svg` | string |  |
| `name.common` | string |  |
| `name.official` | string |  |

## Native endpoint

Through the native REST Countries API, this operation is `GET all?fields=name,flags,cca2,cca3` (base URL `https://restcountries.com/v3.1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-country-names-and-flags.md) for the provider-specific parameters and requirements.

