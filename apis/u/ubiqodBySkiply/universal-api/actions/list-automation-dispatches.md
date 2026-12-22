# Ubiqod by Skiply: List Automation Dispatches



```
POST https://connect.mindcloud.co/v2/universal/apps/ubiqodBySkiply/actions/list-automation-dispatches/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ubiqod by Skiply `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ubiqodBySkiply/actions/list-automation-dispatches/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ubiqodBySkiply/actions/list-automation-dispatches/run', {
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

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | string | no | Dispatch type. Defaults to POWERAUTOMATE in Ubiqod's connector definition. Default: `POWERAUTOMATE`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "appType": "string",
      "id": "string",
      "isEnable": true,
      "label": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `appType` | string | Dispatch application type. |
| `id` | string | Dispatch ID. |
| `isEnable` | boolean | Whether the dispatch is enabled. |
| `label` | string | Dispatch label. |

## Native endpoint

Through the native Ubiqod by Skiply API, this operation is `GET /dispatchs/` (base URL `https://api.ubiqod.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-automation-dispatches.md) for the provider-specific parameters and requirements.

