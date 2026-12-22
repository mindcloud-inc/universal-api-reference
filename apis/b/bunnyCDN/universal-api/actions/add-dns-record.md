# BunnyCDN: Add DNS Record

Creates a new DNS record in BunnyCDN.

```
POST https://connect.mindcloud.co/v2/universal/apps/bunnyCDN/actions/add-dns-record/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BunnyCDN `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bunnyCDN/actions/add-dns-record/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "zoneId": "string",
    "type": "string",
    "name": "Ava Chen",
    "value": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bunnyCDN/actions/add-dns-record/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "zoneId": "string",
      "type": "string",
      "name": "Ava Chen",
      "value": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `zoneId` | string | yes | The Bunny DNS zone ID. |
| `type` | string | yes | DNS record type enum value. |
| `name` | string | yes | DNS record name. |
| `value` | string | yes | DNS record value. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ErrorKey": "string",
      "Field": "string",
      "Message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ErrorKey` | string | Machine-readable Bunny error key returned when the request fails. |
| `Field` | string | Entity field associated with the Bunny error. |
| `Message` | string | Human-readable Bunny error message. |

## Native endpoint

Through the native BunnyCDN API, this operation is `PUT /dnszone/:zoneId/records` (base URL `https://api.bunny.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-dns-record.md) for the provider-specific parameters and requirements.

