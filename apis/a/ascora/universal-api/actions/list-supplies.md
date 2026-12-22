# Ascora: List Supplies

Retrieves supplies from Ascora.

```
POST https://connect.mindcloud.co/v2/universal/apps/ascora/actions/list-supplies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ascora `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ascora/actions/list-supplies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ascora/actions/list-supplies/run', {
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
| `categoryOneId` | string | no | Filter by category one ID. |
| `categoryTwoId` | string | no | Filter by category two ID. |
| `favouriteOnly` | boolean | no | Restrict to favourite supplies only. |
| `filterText` | string | no | Search across part number, supplier part number, description, annotation, and category one name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "results": [
        {}
      ],
      "success": true,
      "totalPages": 1,
      "totalRecords": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `results` | array<object> | Matching supply records. |
| `success` | boolean | Whether Ascora returned the supplies search successfully. |
| `totalPages` | number | Total result pages returned by Ascora. |
| `totalRecords` | number | Total matching supplies. |

## Native endpoint

Through the native Ascora API, this operation is `GET /Inventory/Supplies` (base URL `https://api.ascora.com.au`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-supplies.md) for the provider-specific parameters and requirements.

