# NeetoCal: Update Place

Updates an existing meeting place in NeetoCal.

```
POST https://connect.mindcloud.co/v2/universal/apps/neetoCal/actions/update-meeting-place/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NeetoCal `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/neetoCal/actions/update-meeting-place/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "meeting_sid": "string",
    "id": "string",
    "spot": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/neetoCal/actions/update-meeting-place/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "meeting_sid": "string",
      "id": "string",
      "spot": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `meeting_sid` | string | yes | The scheduling link SID. |
| `id` | string | yes | The meeting place ID. |
| `spot` | string | yes | The meeting place type. |
| `spot_custom_text` | string | no | Custom text for a custom meeting place. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native NeetoCal API returns.

## Native endpoint

Through the native NeetoCal API, this operation is `PUT /meetings/:meeting_sid/spots/:id` (base URL `https://{{credentials.subdomain}}.neetocal.com/api/external/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-meeting-place.md) for the provider-specific parameters and requirements.

