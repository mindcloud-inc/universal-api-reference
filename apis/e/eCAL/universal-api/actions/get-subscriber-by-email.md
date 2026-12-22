# ECAL: Get Subscriber By Email

Retrieves an ECAL subscriber by email address.

```
POST https://connect.mindcloud.co/v2/universal/apps/eCAL/actions/get-subscriber-by-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ECAL `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eCAL/actions/get-subscriber-by-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "emailAddress": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eCAL/actions/get-subscriber-by-email/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "emailAddress": "ava@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `emailAddress` | string | yes | Subscriber email address. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "calendarIds": [
        "string"
      ],
      "ecalId": "string",
      "email": "ava@example.com",
      "firstName": "Ava",
      "lastName": "Chen",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `calendarIds` | array<string> |  |
| `ecalId` | string |  |
| `email` | string |  |
| `firstName` | string |  |
| `lastName` | string |  |
| `status` | string |  |

## Native endpoint

Through the native ECAL API, this operation is `GET /subscriber/:emailAddress` (base URL `https://api.ecal.com/apiv2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-subscriber-by-email.md) for the provider-specific parameters and requirements.

