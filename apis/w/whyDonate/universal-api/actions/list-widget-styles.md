# WhyDonate: List Widget Styles



```
POST https://connect.mindcloud.co/v2/universal/apps/whyDonate/actions/list-widget-styles/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WhyDonate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/whyDonate/actions/list-widget-styles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/whyDonate/actions/list-widget-styles/run', {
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
      "data": {
        "styles": [
          {}
        ]
      },
      "status": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.styles` | array<object> |  |
| `status` | number |  |

## Native endpoint

Through the native WhyDonate API, this operation is `GET /fundraiser/styles` (base URL `https://fundraiser.whydonate.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-widget-styles.md) for the provider-specific parameters and requirements.

