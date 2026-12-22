# Bokun: List Cancellation Policies

Retrieves cancellation policies from the current Bokun vendor.

```
POST https://connect.mindcloud.co/v2/universal/apps/bokun/actions/list-cancellation-policies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bokun `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bokun/actions/list-cancellation-policies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "pageNo": "1",
    "pageSize": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bokun/actions/list-cancellation-policies/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "pageNo": "1",
      "pageSize": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `pageNo` | number | yes | The page number to fetch. Default: `1`. |
| `pageSize` | number | yes | The number of records to fetch per page. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "items": [
        {}
      ],
      "pageNo": 1,
      "pageSize": 1,
      "totalCount": 1,
      "totalPageCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `items` | array<object> |  |
| `pageNo` | number |  |
| `pageSize` | number |  |
| `totalCount` | number |  |
| `totalPageCount` | number |  |

## Native endpoint

Through the native Bokun API, this operation is `GET /restapi/v2.0/cancellation/policies` (base URL `https://api.bokun.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-cancellation-policies.md) for the provider-specific parameters and requirements.

