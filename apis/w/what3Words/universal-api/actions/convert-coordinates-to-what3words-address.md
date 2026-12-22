# What3Words: Convert Coordinates to what3words Address

Retrieves a what3words address from coordinates.

```
POST https://connect.mindcloud.co/v2/universal/apps/what3Words/actions/convert-coordinates-to-what3words-address/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a What3Words `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/what3Words/actions/convert-coordinates-to-what3words-address/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "coordinates": "51.521251,-0.203586"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/what3Words/actions/convert-coordinates-to-what3words-address/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "coordinates": "51.521251,-0.203586"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `coordinates` | string | yes | Latitude and longitude separated by a comma, for example 51.521251,-0.203586. Example: `51.521251,-0.203586`. |
| `language` | string | no | Supported what3words language code. Defaults to English when omitted. Default: `en`. Example: `en`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `format` | list<string> | no | Response format: json or geojson. One of: `geojson`, `json`. Default: `json`. Example: `json`. |
| `locale` | string | no | Optional locale or script-specific code such as mn_la, zh_tr, or oo_la. Example: `mn_la`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "coordinates": {},
      "country": "string",
      "language": "string",
      "locale": "string",
      "map": "string",
      "nearestPlace": "string",
      "square": {},
      "words": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `coordinates` | object | Latitude and longitude of the square center. |
| `country` | string | ISO 3166-1 alpha-2 country code. |
| `language` | string | Language code of the returned address. |
| `locale` | string | Locale of the returned address, when applicable. |
| `map` | string | URL to view the address on the what3words map. |
| `nearestPlace` | string | Nearest place to the what3words address. |
| `square` | object | Bounds of the 3m x 3m square. |
| `words` | string | The what3words address. |

## Native endpoint

Through the native What3Words API, this operation is `GET /convert-to-3wa` (base URL `https://api.what3words.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/convert-coordinates-to-what3words-address.md) for the provider-specific parameters and requirements.

