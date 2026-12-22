# Xola: Retrieve Demographic

Retrieves a demographic from Xola by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/xola/actions/retrieve-demographic/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Xola `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xola/actions/retrieve-demographic/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xola/actions/retrieve-demographic/run', {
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
| `id` | string | yes | Demographic identifier from Xola. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "discount": {
        "amount": 1,
        "amountType": "string"
      },
      "experience": {
        "id": "string"
      },
      "id": "string",
      "label": "string",
      "labelCanonical": "string",
      "object": "string",
      "parent": {
        "id": "string"
      },
      "seller": {
        "id": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `discount.amount` | number | Discount amount. |
| `discount.amountType` | string | Discount amount type. |
| `experience.id` | string | Associated experience identifier. |
| `id` | string | Demographic identifier. |
| `label` | string | Display label. |
| `labelCanonical` | string | Canonical label. |
| `object` | string | Xola object type. |
| `parent.id` | string | Parent demographic identifier. |
| `seller.id` | string | Owning seller identifier. |

## Native endpoint

Through the native Xola API, this operation is `GET /demographics/{id}` (base URL `https://sandbox.xola.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-demographic.md) for the provider-specific parameters and requirements.

