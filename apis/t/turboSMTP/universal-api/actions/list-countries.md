# turboSMTP: List Countries

Retrieves available countries from your turboSMTP account.

```
POST https://connect.mindcloud.co/v2/universal/apps/turboSMTP/actions/list-countries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a turboSMTP `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/turboSMTP/actions/list-countries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/turboSMTP/actions/list-countries/run', {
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
      "": [
        {
          "currency": "string",
          "flag": "string",
          "iso_code": "string",
          "name": "Ava Chen",
          "phonecode": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `[].currency` | string | Country currency code. |
| `[].flag` | string | Country flag emoji. |
| `[].iso_code` | string | Country ISO code. |
| `[].name` | string | Country name. |
| `[].phonecode` | string | Country phone code. |

## Native endpoint

Through the native turboSMTP API, this operation is `GET /meta/countries` (base URL `https://pro.api.serversmtp.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-countries.md) for the provider-specific parameters and requirements.

