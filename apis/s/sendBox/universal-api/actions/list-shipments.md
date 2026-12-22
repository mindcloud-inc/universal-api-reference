# SendBox: List Shipments



```
POST https://connect.mindcloud.co/v2/universal/apps/sendBox/actions/list-shipments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SendBox `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sendBox/actions/list-shipments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sendBox/actions/list-shipments/run', {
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
| `page` | number | no | Page number to fetch. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "custom_params": {},
      "filter_by": {},
      "page_by": {},
      "query": "string",
      "results": [
        {}
      ],
      "sort_by": [
        {}
      ],
      "view": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `custom_params` | object |  |
| `filter_by` | object |  |
| `page_by` | object |  |
| `query` | string |  |
| `results` | array<object> |  |
| `sort_by` | array<object> |  |
| `view` | string |  |

## Native endpoint

Through the native SendBox API, this operation is `GET /shipping/shipments` (base URL `https://live.sendbox.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-shipments.md) for the provider-specific parameters and requirements.

