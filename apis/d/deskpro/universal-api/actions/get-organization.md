# Deskpro: Get Organization

Retrieves an organization record from Deskpro.

```
POST https://connect.mindcloud.co/v2/universal/apps/deskpro/actions/get-organization/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Deskpro `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deskpro/actions/get-organization/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationId": "1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deskpro/actions/get-organization/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationId": "1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `organizationId` | number | yes | Example: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "chatsCount": 1,
      "dateCreated": "2026-05-07T12:00:00.000Z",
      "emailDomains": [
        "ava@example.com"
      ],
      "id": 1,
      "importance": 1,
      "name": "Ava Chen",
      "parent": 1,
      "phoneNumbers": [
        "string"
      ],
      "summary": "string",
      "ticketsCount": 1,
      "userGroups": [
        1
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `chatsCount` | number |  |
| `dateCreated` | date |  |
| `emailDomains[]` | string |  |
| `id` | number |  |
| `importance` | number |  |
| `name` | string |  |
| `parent` | number |  |
| `phoneNumbers[]` | string |  |
| `summary` | string |  |
| `ticketsCount` | number |  |
| `userGroups[]` | number |  |

## Native endpoint

Through the native Deskpro API, this operation is `GET /organizations/:organizationId` (base URL `{{credentials.helpdeskUrl}}/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-organization.md) for the provider-specific parameters and requirements.

