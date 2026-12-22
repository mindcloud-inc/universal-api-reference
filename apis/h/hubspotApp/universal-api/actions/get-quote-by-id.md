# HubSpot: Get Quote by ID

Retrieves a quote from HubSpot by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/hubspotApp/actions/get-quote-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HubSpot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hubspotApp/actions/get-quote-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "quoteId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hubspotApp/actions/get-quote-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "quoteId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `quoteId` | string | yes | HubSpot quote record ID. |
| `properties` | string<string> | no | Accepts multiple values in one string, delimited by `,`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `associations` | string<string> | no | Associated object types to include as associated IDs, such as line_items. Accepts multiple values in one string, delimited by `,`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived": true,
      "associations": {
        "lineItems": {
          "results": {
            "id": "string",
            "type": "string"
          }
        }
      },
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "properties": {},
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean | Whether the quote is archived. |
| `associations` | object | Associations returned when associated object types are requested. |
| `associations.lineItems` | object | Line item association results for the quote. |
| `associations.lineItems.results` | array<object> | Associated line item records. |
| `associations.lineItems.results.id` | string | The associated line item record ID. |
| `associations.lineItems.results.type` | string | The HubSpot association type identifier. |
| `createdAt` | date | When the quote was created. |
| `id` | string | The quote record ID. |
| `properties` | object | The returned quote properties. |
| `updatedAt` | date | When the quote was last updated. |
| `url` | string | The HubSpot quote record URL. |

## Native endpoint

Through the native HubSpot API, this operation is `GET crm/v3/objects/quotes/:quoteId` (base URL `https://api.hubapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-quote-by-id.md) for the provider-specific parameters and requirements.

