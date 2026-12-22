# Datagma: Search Phone Numbers

Finds phone numbers in Datagma by email or profile.

```
POST https://connect.mindcloud.co/v2/universal/apps/datagma/actions/search-phone-numbers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Datagma `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datagma/actions/search-phone-numbers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/datagma/actions/search-phone-numbers/run', {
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
| `username` | string | no | Social profile URL or username used as the starting point for phone lookup. |
| `email` | string | no | Email address used as the starting point for phone lookup. |
| `minimum_match` | string | no | Minimum match threshold for the phone search. |
| `whatsapp_check` | string | no | Set true to verify whether a matched number is linked to WhatsApp. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "availableData": {},
      "availableSources": 1,
      "creditBurn": 1,
      "httpStatusCode": 1,
      "person": {},
      "personsCount": 1,
      "possible_persons": [
        {}
      ],
      "query": {},
      "visibleSources": 1,
      "warnings": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `availableData` | object |  |
| `availableSources` | number |  |
| `creditBurn` | number |  |
| `httpStatusCode` | number |  |
| `person` | object |  |
| `personsCount` | number |  |
| `possible_persons` | array<object> |  |
| `query` | object |  |
| `visibleSources` | number |  |
| `warnings` | array<string> |  |

## Native endpoint

Through the native Datagma API, this operation is `GET /v1/search` (base URL `https://gateway.datagma.net/api/ingress`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-phone-numbers.md) for the provider-specific parameters and requirements.

