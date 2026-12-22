# LEADTEX: List Contacts With Details

Retrieves contacts with related details from LEADTEX.

```
POST https://connect.mindcloud.co/v2/universal/apps/lEADTEX/actions/list-contacts-with-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LEADTEX `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lEADTEX/actions/list-contacts-with-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "with": "tags,variables"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lEADTEX/actions/list-contacts-with-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "with": "tags,variables"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `with` | string | yes | Additional contact entities to include. Use tags,variables for this action. Default: `tags,variables`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "bot_id": 1,
        "created_at": "2026-05-07T12:00:00.000Z",
        "email": "ava@example.com",
        "id": 1,
        "messenger": "string",
        "name": "Ava Chen",
        "phone": "string",
        "tags": [
          "string"
        ],
        "variables": [
          {}
        ]
      },
      "links": {},
      "meta": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> |  |
| `data.bot_id` | number |  |
| `data.created_at` | date |  |
| `data.email` | string |  |
| `data.id` | number |  |
| `data.messenger` | string |  |
| `data.name` | string |  |
| `data.phone` | string |  |
| `data.tags` | array<string> |  |
| `data.variables` | array<object> |  |
| `links` | object |  |
| `meta` | object |  |

## Native endpoint

Through the native LEADTEX API, this operation is `GET /getContacts?api_token={{credentials.apiKey}}` (base URL `https://app.leadteh.ru/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-contacts-with-details.md) for the provider-specific parameters and requirements.

