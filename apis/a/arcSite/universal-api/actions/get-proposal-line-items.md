# ArcSite: Get Proposal Line Items

Retrieves proposal line items from an ArcSite drawing.

```
POST https://connect.mindcloud.co/v2/universal/apps/arcSite/actions/get-proposal-line-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ArcSite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/arcSite/actions/get-proposal-line-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "drawingId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/arcSite/actions/get-proposal-line-items/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "drawingId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `drawingId` | string | yes | The ID of the drawing. |
| `drawingVersionId` | string | no | The ID of the drawing version. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "discount": 1,
      "discountDescription": {},
      "drawingVersionId": "string",
      "markup": 1,
      "markupDescription": {},
      "subtotal": 1,
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `discount` | number |  |
| `discountDescription` | object |  |
| `drawingVersionId` | string |  |
| `markup` | number |  |
| `markupDescription` | object |  |
| `subtotal` | number |  |
| `total` | number |  |

## Native endpoint

Through the native ArcSite API, this operation is `GET /drawings/:drawingId/line_items` (base URL `https://api.arcsite.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-proposal-line-items.md) for the provider-specific parameters and requirements.

