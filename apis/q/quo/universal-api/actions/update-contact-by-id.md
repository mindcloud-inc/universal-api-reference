# Quo: Update Contact By ID

Updates an existing contact in Quo.

```
POST https://connect.mindcloud.co/v2/universal/apps/quo/actions/update-contact-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Quo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quo/actions/update-contact-by-id/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quo/actions/update-contact-by-id/run', {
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
| `customFields[]` | array<object> | no |  |
| `defaultFields` | object | no |  |
| `defaultFields.company` | string | no |  |
| `defaultFields.emails[]` | array<string> | no |  |
| `defaultFields.firstName` | string | no |  |
| `defaultFields.lastName` | string | no |  |
| `defaultFields.phoneNumbers[]` | array<string> | no |  |
| `defaultFields.role` | string | no |  |
| `externalId` | string | no |  |
| `id` | string | yes |  |
| `source` | string | no |  |
| `sourceUrl` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "createdByUserId": "string",
      "defaultFields": {
        "company": {},
        "firstName": "Ava",
        "lastName": "Chen",
        "role": {}
      },
      "externalId": {},
      "id": "string",
      "source": "string",
      "sourceUrl": {},
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string |  |
| `createdByUserId` | string |  |
| `defaultFields.company` | object |  |
| `defaultFields.firstName` | string |  |
| `defaultFields.lastName` | string |  |
| `defaultFields.role` | object |  |
| `externalId` | object |  |
| `id` | string |  |
| `source` | string |  |
| `sourceUrl` | object |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Quo API, this operation is `PATCH /contacts/:id` (base URL `https://api.openphone.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-contact-by-id.md) for the provider-specific parameters and requirements.

