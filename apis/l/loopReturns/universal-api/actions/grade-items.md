# Loop Returns: Grade Items

Grade the condition of return line items.

```
POST https://connect.mindcloud.co/v2/universal/apps/loopReturns/actions/grade-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Loop Returns `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loopReturns/actions/grade-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "items[].line_item_id": 1,
    "items[].description": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/loopReturns/actions/grade-items/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "items[].line_item_id": 1,
      "items[].description": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `items[]` | array<object> | no | An array of items to grade. Max 30 items per request. |
| `items[].line_item_id` | number | yes | (required) The unique identifier associated with the line item. |
| `items[].description` | string | yes | The description of the item's condition. Max 255 characters. |
| `items[].condition_category` | list<string> | no | The condition of the returned item. Available options: `grade_a`, `grade_b`, `grade_c`, `grade_d`, `incorrect_item`, `missing, junk` |
| `items[].return_processor` | string | no | The email address of the warehouse partner used to process returns. Max 100 characters. |
| `items[].note` | string | no | Any additional notes on the item's condition. |
| `items[].images[]` | array<string> | no | Add up to 5 images to show the items condition. Max 5 URLs Max 2048 characters. |
| `items[].inspected_at` | string | no | The date and time at which the item was inspected, using the ISO 8601 date format. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Loop Returns API returns.

## Native endpoint

Through the native Loop Returns API, this operation is `POST https://api.loopreturns.com/api/v1/dispositioning/grade` (base URL `https://api.loopreturns.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/grade-items.md) for the provider-specific parameters and requirements.

