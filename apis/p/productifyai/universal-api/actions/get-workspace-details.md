# Productify.ai: Get Workspace Details



```
POST https://connect.mindcloud.co/v2/universal/apps/productifyai/actions/get-workspace-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Productify.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/productifyai/actions/get-workspace-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/productifyai/actions/get-workspace-details/run', {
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
      "apiKeyName": "Ava Chen",
      "defaultLanguage": "string",
      "description": "string",
      "heading": "string",
      "isEnterprise": true,
      "modelState": {},
      "name": "Ava Chen",
      "unitOfMeasure": "string",
      "wasSuccessful": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `apiKeyName` | string |  |
| `defaultLanguage` | string |  |
| `description` | string |  |
| `heading` | string |  |
| `isEnterprise` | boolean |  |
| `modelState` | object |  |
| `name` | string |  |
| `unitOfMeasure` | string |  |
| `wasSuccessful` | boolean |  |

## Native endpoint

Through the native Productify.ai API, this operation is `GET /workspace/detail` (base URL `https://api.productify.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-workspace-details.md) for the provider-specific parameters and requirements.

