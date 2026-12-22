# TouchBasePro: Get Segment

Retrieves a segment from TouchBasePro.

```
POST https://connect.mindcloud.co/v2/universal/apps/touchBasePro/actions/get-segment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TouchBasePro `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/touchBasePro/actions/get-segment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/touchBasePro/actions/get-segment/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "activeSubscribers": 1,
      "listId": "string",
      "ruleGroups": [
        [
          {}
        ]
      ],
      "segmentId": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activeSubscribers` | number |  |
| `listId` | string |  |
| `ruleGroups[]` | array<object> |  |
| `ruleGroups[].rules[]` | array<object> |  |
| `ruleGroups[].rules[].clause` | string |  |
| `ruleGroups[].rules[].ruleType` | string |  |
| `segmentId` | string |  |
| `title` | string |  |

## Native endpoint

Through the native TouchBasePro API, this operation is `GET /email/segments/{segmentId}` (base URL `https://api.touchbasepro.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-segment.md) for the provider-specific parameters and requirements.

