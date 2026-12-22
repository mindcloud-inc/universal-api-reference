# 2Smart Cloud: All references



```
POST https://connect.mindcloud.co/v2/universal/apps/smartCloud/actions/list-share-v1-references/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 2Smart Cloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartCloud/actions/list-share-v1-references/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartCloud/actions/list-share-v1-references/run', {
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
      "firmware_bases": [
        {}
      ],
      "firmware_build_statuses": [
        "string"
      ],
      "firmware_build_types": [
        "string"
      ],
      "mcu_types": [
        {}
      ],
      "product_statuses": [
        "string"
      ],
      "release_types": [
        "string"
      ],
      "timelines_intervals": [
        "string"
      ],
      "timelines_periods": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `firmware_bases` | array<object> |  |
| `firmware_build_statuses` | array<string> |  |
| `firmware_build_types` | array<string> |  |
| `mcu_types` | array<object> |  |
| `product_statuses` | array<string> |  |
| `release_types` | array<string> |  |
| `timelines_intervals` | array<string> |  |
| `timelines_periods` | array<string> |  |

## Native endpoint

Through the native 2Smart Cloud API, this operation is `GET /share/v1/references` (base URL `https://cloud.2smart.com/robot/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-share-v1-references.md) for the provider-specific parameters and requirements.

