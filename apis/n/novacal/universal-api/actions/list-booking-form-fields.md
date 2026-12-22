# Novacal: List Booking Form Fields

Retrieves booking form fields from Novacal.

```
POST https://connect.mindcloud.co/v2/universal/apps/novacal/actions/list-booking-form-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Novacal `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/novacal/actions/list-booking-form-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/novacal/actions/list-booking-form-fields/run', {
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
      "id": 1,
      "identifier": "string",
      "is_active": true,
      "is_required": true,
      "label": "string",
      "options": [
        "string"
      ],
      "placeholder": "string",
      "position": 1,
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number | Booking form field ID. |
| `identifier` | string | Field identifier. |
| `is_active` | boolean | Whether the field is active. |
| `is_required` | boolean | Whether the field is required. |
| `label` | string | Field label. |
| `options` | array<string> | Choice options. |
| `placeholder` | string | Placeholder text. |
| `position` | number | Field display position. |
| `type` | string | Field type. |

## Native endpoint

Through the native Novacal API, this operation is `GET /v1/event-types/:eventType/booking-forms` (base URL `https://api.novacal.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-booking-form-fields.md) for the provider-specific parameters and requirements.

