# Insightful: List Employees

Retrieves employees from your Insightful account.

```
POST https://connect.mindcloud.co/v2/universal/apps/insightful/actions/list-employees/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Insightful `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/insightful/actions/list-employees/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/insightful/actions/list-employees/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `select` | string | no | Comma-separated employee fields to return. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "deactivated": 1,
      "email": "ava@example.com",
      "id": "string",
      "identifier": "string",
      "invited": 1,
      "modelName": "Ava Chen",
      "name": "Ava Chen",
      "pseudonymId": 1,
      "sharedSettingsId": "string",
      "teamId": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date |  |
| `deactivated` | number |  |
| `email` | string |  |
| `id` | string |  |
| `identifier` | string |  |
| `invited` | number |  |
| `modelName` | string |  |
| `name` | string |  |
| `pseudonymId` | number |  |
| `sharedSettingsId` | string |  |
| `teamId` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Insightful API, this operation is `GET /employee` (base URL `https://app.insightful.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-employees.md) for the provider-specific parameters and requirements.

