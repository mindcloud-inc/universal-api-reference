# Kite Suite: Get all automation conditions



```
POST https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/get-all-automation-conditions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kite Suite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/get-all-automation-conditions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/get-all-automation-conditions/run', {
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
      "actions": [
        "string"
      ],
      "createdBy": "string",
      "description": "string",
      "events": [
        "string"
      ],
      "eventType": "string",
      "isActive": true,
      "isTrashed": true,
      "trigger": {},
      "workspace": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `actions` | array |  |
| `createdBy` | string | The ID of the user who created the automation |
| `description` | string |  |
| `events` | array |  |
| `eventType` | string | The type of event |
| `isActive` | boolean |  |
| `isTrashed` | boolean |  |
| `trigger` | object |  |
| `workspace` | string | The ID of the workspace |

## Native endpoint

Through the native Kite Suite API, this operation is `GET /api/v1/automation` (base URL `https://api.kitesuite.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-all-automation-conditions.md) for the provider-specific parameters and requirements.

