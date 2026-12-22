# Middesk: Retrieve a registration request

Retrieves a registration request from Middesk.

```
POST https://connect.mindcloud.co/v2/universal/apps/middesk/actions/get-registration-request/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Middesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/middesk/actions/get-registration-request/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/middesk/actions/get-registration-request/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | ID of the registration request to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "agencies": [
        {}
      ],
      "companyId": "string",
      "createdAt": "string",
      "externalId": "string",
      "id": "string",
      "inviteLink": "https://example.com",
      "items": [
        {}
      ],
      "object": "string",
      "state": "string",
      "status": "string",
      "submittedAt": "string",
      "taxRegistration": {},
      "taxRegistrationTypes": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `agencies` | array<object> |  |
| `companyId` | string |  |
| `createdAt` | string |  |
| `externalId` | string |  |
| `id` | string |  |
| `inviteLink` | string |  |
| `items` | array<object> |  |
| `object` | string |  |
| `state` | string |  |
| `status` | string |  |
| `submittedAt` | string |  |
| `taxRegistration` | object |  |
| `taxRegistrationTypes` | array<string> |  |

## Native endpoint

Through the native Middesk API, this operation is `GET /partner/registration_requests/:id` (base URL `https://api.middesk.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-registration-request.md) for the provider-specific parameters and requirements.

