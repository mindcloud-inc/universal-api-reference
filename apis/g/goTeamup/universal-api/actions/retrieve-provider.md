# GoTeamup: Retrieve Provider

Retrieves a provider from GoTeamup.

```
POST https://connect.mindcloud.co/v2/universal/apps/goTeamup/actions/retrieve-provider/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GoTeamup `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goTeamup/actions/retrieve-provider/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goTeamup/actions/retrieve-provider/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | The TeamUp provider ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "country": "string",
      "currency": {
        "isoCurrencyCode": "string",
        "position": "string",
        "symbol": "string"
      },
      "description": "string",
      "id": 1,
      "isMarketingPreferenceOnCustomerForms": true,
      "logo": {
        "originalHeight": {},
        "originalWidth": {},
        "url": "https://example.com"
      },
      "name": "Ava Chen",
      "object": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `country` | string |  |
| `currency.isoCurrencyCode` | string |  |
| `currency.position` | string |  |
| `currency.symbol` | string |  |
| `description` | string |  |
| `id` | number |  |
| `isMarketingPreferenceOnCustomerForms` | boolean |  |
| `logo.originalHeight` | object |  |
| `logo.originalWidth` | object |  |
| `logo.url` | string |  |
| `name` | string |  |
| `object` | string |  |

## Native endpoint

Through the native GoTeamup API, this operation is `GET /providers/:id` (base URL `https://goteamup.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-provider.md) for the provider-specific parameters and requirements.

