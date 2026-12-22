# Privy: List Condition Set Items

Retrieves items from a Privy condition set.

```
POST https://connect.mindcloud.co/v2/universal/apps/privy/actions/list-condition-set-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Privy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/privy/actions/list-condition-set-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "conditionSetId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/privy/actions/list-condition-set-items/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "conditionSetId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `conditionSetId` | string | yes | Privy condition set ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "items": [
        {
          "condition_set_id": "string",
          "created_at": 1,
          "id": "string",
          "value": "string"
        }
      ],
      "next_cursor": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `items[].condition_set_id` | string |  |
| `items[].created_at` | number |  |
| `items[].id` | string |  |
| `items[].value` | string |  |
| `next_cursor` | string |  |

## Native endpoint

Through the native Privy API, this operation is `GET /v1/condition_sets/{{conditionSetId}}/condition_set_items` (base URL `https://api.privy.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-condition-set-items.md) for the provider-specific parameters and requirements.

