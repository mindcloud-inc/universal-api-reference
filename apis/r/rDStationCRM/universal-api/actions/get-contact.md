# RD Station CRM: Get Contact

Retrieves contact details from RD Station CRM.

```
POST https://connect.mindcloud.co/v2/universal/apps/rDStationCRM/actions/get-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RD Station CRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rDStationCRM/actions/get-contact/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rDStationCRM/actions/get-contact/run', {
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
| `id` | string | yes | Contact identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "contextOrigin": "string",
        "createdAt": "string",
        "customFields": {},
        "emails": [
          [
            {}
          ]
        ],
        "id": "string",
        "legalBases": [
          [
            "string"
          ]
        ],
        "name": "Ava Chen",
        "phones": [
          [
            {}
          ]
        ],
        "socialProfiles": [
          [
            "string"
          ]
        ],
        "updatedAt": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object |  |
| `data.contextOrigin` | string |  |
| `data.createdAt` | string |  |
| `data.customFields` | object |  |
| `data.emails[]` | array<object> |  |
| `data.emails[].email` | string |  |
| `data.id` | string |  |
| `data.legalBases[]` | array<string> |  |
| `data.name` | string |  |
| `data.phones[]` | array<object> |  |
| `data.phones[].phone` | string |  |
| `data.socialProfiles[]` | array<string> |  |
| `data.updatedAt` | string |  |

## Native endpoint

Through the native RD Station CRM API, this operation is `GET /contacts/:id` (base URL `https://api.rd.services/crm/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contact.md) for the provider-specific parameters and requirements.

