# ECAL: Bulk Update Events By Reference Type

Updates ECAL events by reference type.

```
POST https://connect.mindcloud.co/v2/universal/apps/eCAL/actions/bulk-update-events-by-reference-type/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ECAL `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eCAL/actions/bulk-update-events-by-reference-type/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "referenceType": "string",
    "requestBody": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eCAL/actions/bulk-update-events-by-reference-type/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "referenceType": "string",
      "requestBody": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `referenceType` | string | yes | Reference type used to bulk update matching events. |
| `requestBody` | object | yes | JSON object matching ECAL's bulk event update payload. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "calendarId": "string",
      "id": "string",
      "name": "Ava Chen",
      "reference": "string",
      "referenceType": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `calendarId` | string |  |
| `id` | string |  |
| `name` | string |  |
| `reference` | string |  |
| `referenceType` | string |  |
| `status` | string |  |

## Native endpoint

Through the native ECAL API, this operation is `PUT /events/:referenceType` (base URL `https://api.ecal.com/apiv2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/bulk-update-events-by-reference-type.md) for the provider-specific parameters and requirements.

