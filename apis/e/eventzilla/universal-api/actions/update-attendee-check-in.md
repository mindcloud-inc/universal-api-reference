# Eventzilla: Update Attendee Check-In

Updates attendee check-in status in Eventzilla.

```
POST https://connect.mindcloud.co/v2/universal/apps/eventzilla/actions/update-attendee-check-in/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Eventzilla `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eventzilla/actions/update-attendee-check-in/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "barcode": "string",
    "eventCheckIn": true
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eventzilla/actions/update-attendee-check-in/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "barcode": "string",
      "eventCheckIn": true
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `barcode` | string | yes |  |
| `eventCheckIn` | boolean | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "checkinstatus": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `checkinstatus` | object |  |

## Native endpoint

Through the native Eventzilla API, this operation is `POST /attendees/checkin` (base URL `https://www.eventzillaapi.net/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-attendee-check-in.md) for the provider-specific parameters and requirements.

