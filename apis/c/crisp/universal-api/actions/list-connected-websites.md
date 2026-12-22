# Crisp: List Connected Websites

Retrieves connected websites from Crisp.

```
POST https://connect.mindcloud.co/v2/universal/apps/crisp/actions/list-connected-websites/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Crisp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/crisp/actions/list-connected-websites/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/crisp/actions/list-connected-websites/run', {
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
| `pageNumber` | number | no | The page number for website paging. Default: `1`. |
| `filterConfigured` | boolean | no | Restrict to configured plugins only (1 or 0). |
| `includePlan` | boolean | no | Include the website plan subscription in the response (1 or 0). |

## Response

```json
{
  "success": true,
  "data": [
    {
      "plan": {},
      "price": 1,
      "settings": {},
      "token": "string",
      "websiteId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `plan` | object |  |
| `price` | number |  |
| `settings` | object |  |
| `token` | string |  |
| `websiteId` | string |  |

## Native endpoint

Through the native Crisp API, this operation is `GET /plugin/connect/websites/all/:page_number` (base URL `https://api.crisp.chat/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-connected-websites.md) for the provider-specific parameters and requirements.

