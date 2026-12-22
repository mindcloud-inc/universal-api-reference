# Power Assist: Remove First Array Item

Removes the first matching array item with Power Assist.

```
POST https://connect.mindcloud.co/v2/universal/apps/powerAssist/actions/remove-first-array-item/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Power Assist `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/powerAssist/actions/remove-first-array-item/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "array[]": [
      {}
    ],
    "propertyName": "Ava Chen",
    "comparison": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/powerAssist/actions/remove-first-array-item/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "array[]": [{}],
      "propertyName": "Ava Chen",
      "comparison": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `array[]` | array<object> | yes | Array of items to remove from. |
| `propertyName` | string | yes | Use this for simple values, or the object property to compare. |
| `comparison` | string | yes | Comparison operation to apply. |
| `value` | string | no | Value to compare against. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `valueType` | string | no | Optional type of the comparison value. If blank, the value is treated as a string. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Result": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Result` | array<object> | Array after removing the first matching item. |

## Native endpoint

Through the native Power Assist API, this operation is `POST /api/array/removeFirst` (base URL `https://power-assist.p.rapidapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/remove-first-array-item.md) for the provider-specific parameters and requirements.

