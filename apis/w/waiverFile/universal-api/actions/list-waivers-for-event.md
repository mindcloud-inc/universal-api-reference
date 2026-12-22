# WaiverFile: List Waivers for Event

Retrieves waivers for an event from WaiverFile.

```
POST https://connect.mindcloud.co/v2/universal/apps/waiverFile/actions/list-waivers-for-event/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WaiverFile `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/waiverFile/actions/list-waivers-for-event/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "waiverEventID": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/waiverFile/actions/list-waivers-for-event/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "waiverEventID": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `waiverEventID` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "?xml": {},
      "ArrayOfWaiver": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `?xml` | object |  |
| `ArrayOfWaiver` | object |  |

## Native endpoint

Through the native WaiverFile API, this operation is `GET /GetWaiversForEvent` (base URL `https://api.waiverfile.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-waivers-for-event.md) for the provider-specific parameters and requirements.

