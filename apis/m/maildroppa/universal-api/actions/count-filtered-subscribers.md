# Maildroppa: Count Filtered Subscribers

Counts Maildroppa subscribers by segment expression.

```
POST https://connect.mindcloud.co/v2/universal/apps/maildroppa/actions/count-filtered-subscribers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Maildroppa `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/maildroppa/actions/count-filtered-subscribers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/maildroppa/actions/count-filtered-subscribers/run', {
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
| `filterGroups[]` | array | no | Filter groups that compose this expression. |
| `operator` | string | no | Logical operator that applies between filter groups. |
| `status` | string | no | Subscriber status filter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "formattedValue": "string",
      "value": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `formattedValue` | string | A formatted string representation of the numeric value. This might include locale-specific formatting like commas or currency symbols. |
| `value` | number | The numeric value. |

## Native endpoint

Through the native Maildroppa API, this operation is `POST /subscribers/filtered-count` (base URL `https://api.maildroppa.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/count-filtered-subscribers.md) for the provider-specific parameters and requirements.

