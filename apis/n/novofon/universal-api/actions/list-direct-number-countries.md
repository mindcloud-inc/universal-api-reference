# Novofon: List Direct Number Countries

Retrieves direct number countries from Novofon.

```
POST https://connect.mindcloud.co/v2/universal/apps/novofon/actions/list-direct-number-countries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Novofon `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/novofon/actions/list-direct-number-countries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/novofon/actions/list-direct-number-countries/run', {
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
| `language` | string | no | Optional response language. If omitted, Novofon uses the account language. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "info": [
        {
          "countryCode": "string",
          "countryCodeIso": "string",
          "name": "Ava Chen"
        }
      ],
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `info[].countryCode` | string |  |
| `info[].countryCodeIso` | string |  |
| `info[].name` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Novofon API, this operation is `GET /v1/direct_numbers/countries/` (base URL `https://api.novofon.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-direct-number-countries.md) for the provider-specific parameters and requirements.

