# Lexware Office: Retrieve Article

Retrieves an article from Lexware Office.

```
POST https://connect.mindcloud.co/v2/universal/apps/lexwareOffice/actions/retrieve-article/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lexware Office `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lexwareOffice/actions/retrieve-article/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lexwareOffice/actions/retrieve-article/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The Lexware article ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived": true,
      "articleNumber": "string",
      "createdDate": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "gtin": "string",
      "id": "string",
      "note": "string",
      "organizationId": "string",
      "price": {
        "grossPrice": 1,
        "leadingPrice": "string",
        "netPrice": 1,
        "taxRate": 1
      },
      "title": "string",
      "type": "string",
      "unitName": "Ava Chen",
      "updatedDate": "2026-05-07T12:00:00.000Z",
      "version": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean |  |
| `articleNumber` | string |  |
| `createdDate` | date |  |
| `description` | string |  |
| `gtin` | string |  |
| `id` | string |  |
| `note` | string |  |
| `organizationId` | string |  |
| `price` | object |  |
| `price.grossPrice` | number |  |
| `price.leadingPrice` | string |  |
| `price.netPrice` | number |  |
| `price.taxRate` | number |  |
| `title` | string |  |
| `type` | string |  |
| `unitName` | string |  |
| `updatedDate` | date |  |
| `version` | number |  |

## Native endpoint

Through the native Lexware Office API, this operation is `GET /v1/articles/:id` (base URL `https://api.lexware.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-article.md) for the provider-specific parameters and requirements.

