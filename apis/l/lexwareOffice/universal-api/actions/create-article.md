# Lexware Office: Create Article

Creates a new article in Lexware Office.

```
POST https://connect.mindcloud.co/v2/universal/apps/lexwareOffice/actions/create-article/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lexware Office `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lexwareOffice/actions/create-article/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "title": "string",
    "type": "string",
    "unitName": "Ava Chen",
    "price.leadingPrice": "NET",
    "price.taxRate": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lexwareOffice/actions/create-article/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "title": "string",
      "type": "string",
      "unitName": "Ava Chen",
      "price.leadingPrice": "NET",
      "price.taxRate": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `title` | string | yes | The article title. |
| `description` | string | no | The article description. |
| `type` | string | yes | The article type. |
| `articleNumber` | string | no | The article number. |
| `gtin` | string | no | The article GTIN. |
| `note` | string | no | An internal note for the article. |
| `unitName` | string | yes | The sales unit name. |
| `price.leadingPrice` | string | yes | Whether Lexware should treat NET or GROSS as the leading price. Default: `NET`. |
| `price.netPrice` | number | no | The net price when the leading price is NET. |
| `price.grossPrice` | number | no | The gross price when the leading price is GROSS. |
| `price.taxRate` | number | yes | The article tax rate. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdDate": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "resourceUri": "string",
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
| `createdDate` | date |  |
| `id` | string |  |
| `resourceUri` | string |  |
| `updatedDate` | date |  |
| `version` | number |  |

## Native endpoint

Through the native Lexware Office API, this operation is `POST /v1/articles` (base URL `https://api.lexware.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-article.md) for the provider-specific parameters and requirements.

