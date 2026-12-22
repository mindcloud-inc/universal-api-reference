# PPM Express: List Resource Calendar Exceptions



```
POST https://connect.mindcloud.co/v2/universal/apps/pPMExpress/actions/list-resource-calendar-exceptions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PPM Express `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pPMExpress/actions/list-resource-calendar-exceptions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "f13a87b7-d7b2-4ee8-a530-3b7c954502dc"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pPMExpress/actions/list-resource-calendar-exceptions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "f13a87b7-d7b2-4ee8-a530-3b7c954502dc"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The resource calendar ID whose exceptions to list. Default: `f13a87b7-d7b2-4ee8-a530-3b7c954502dc`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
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
| `data` | array<object> | The resource calendar exceptions. |

## Native endpoint

Through the native PPM Express API, this operation is `GET /@:tenantName/v1.0/resourcecalendar/:id/exceptions` (base URL `https://api-us.ppm.express`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-resource-calendar-exceptions.md) for the provider-specific parameters and requirements.

