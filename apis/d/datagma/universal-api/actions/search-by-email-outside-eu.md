# Datagma: Search By Email (outside EU)

Finds contacts in Datagma by email outside the EU.

```
POST https://connect.mindcloud.co/v2/universal/apps/datagma/actions/search-by-email-outside-eu/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Datagma `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datagma/actions/search-by-email-outside-eu/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/datagma/actions/search-by-email-outside-eu/run', {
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
| `email` | string | no | Target email address to search by. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "miscellaneous": {},
      "networkingHighlights": {},
      "personalInformation": {},
      "positions": {},
      "schools": {},
      "skillsAndEndorsements": {},
      "userGeneratedContents": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `miscellaneous` | object |  |
| `networkingHighlights` | object |  |
| `personalInformation` | object |  |
| `positions` | object |  |
| `schools` | object |  |
| `skillsAndEndorsements` | object |  |
| `userGeneratedContents` | object |  |

## Native endpoint

Through the native Datagma API, this operation is `GET /v1/reverse_email` (base URL `https://gateway.datagma.net/api/ingress`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-by-email-outside-eu.md) for the provider-specific parameters and requirements.

