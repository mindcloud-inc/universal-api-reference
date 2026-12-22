# Signaturit: List Certified SMS

Retrieves certified SMS messages from Signaturit.

```
POST https://connect.mindcloud.co/v2/universal/apps/signaturit/actions/list-certified-sms/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Signaturit `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/signaturit/actions/list-certified-sms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/signaturit/actions/list-certified-sms/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `limit` | number | no | Max number of SMS to retrieve. Default: `100`. Example: `100`. |
| `offset` | number | no | Results offset. Default: `0`. Example: `0`. |
| `status` | string | no | Filter SMS by status. Example: `sent`. |
| `since` | string | no | Return SMS sent on or after this date. Example: `2026-03-18`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "certificates": [
        {
          "created_at": "string",
          "events": [
            {
              "created_at": "string",
              "type": "string"
            }
          ],
          "id": "string",
          "name": "Ava Chen",
          "phone": "string",
          "status": "string"
        }
      ],
      "created_at": "string",
      "id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `certificates[].created_at` | string |  |
| `certificates[].events[].created_at` | string |  |
| `certificates[].events[].type` | string |  |
| `certificates[].id` | string |  |
| `certificates[].name` | string |  |
| `certificates[].phone` | string |  |
| `certificates[].status` | string |  |
| `created_at` | string |  |
| `id` | string |  |

## Native endpoint

Through the native Signaturit API, this operation is `GET /sms.json` (base URL `https://api.sandbox.signaturit.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-certified-sms.md) for the provider-specific parameters and requirements.

