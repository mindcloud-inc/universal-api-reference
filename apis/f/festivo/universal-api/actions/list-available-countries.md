# Festivo: List Available Countries

Retrieves available country codes from Festivo.

```
POST https://connect.mindcloud.co/v2/universal/apps/festivo/actions/list-available-countries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Festivo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/festivo/actions/list-available-countries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/festivo/actions/list-available-countries/run', {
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
| `code` | string | no | Optional ISO 3166-1 alpha-2 country code filter, for example US. Example: `US`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | string | Supported ISO 3166-1 alpha-2 country code. |

## Native endpoint

Through the native Festivo API, this operation is `GET /public-holidays/countries` (base URL `https://api.getfestivo.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-available-countries.md) for the provider-specific parameters and requirements.

