# ContentStudio: List Workspaces

Retrieves workspaces for the authenticated user from ContentStudio.

```
POST https://connect.mindcloud.co/v2/universal/apps/contentStudio/actions/list-workspaces/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ContentStudio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/contentStudio/actions/list-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/contentStudio/actions/list-workspaces/run', {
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
| `page` | number | no | Page number for pagination. |
| `per_page` | number | no | Number of items per page. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "companyLogo": "string",
      "companyName": "Ava Chen",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "Id": "string",
      "logo": "string",
      "name": "Ava Chen",
      "onHold": true,
      "policy": {},
      "slug": "string",
      "timezone": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `companyLogo` | string |  |
| `companyName` | string |  |
| `createdAt` | date |  |
| `Id` | string |  |
| `logo` | string |  |
| `name` | string |  |
| `onHold` | boolean |  |
| `policy` | object |  |
| `slug` | string |  |
| `timezone` | string |  |

## Native endpoint

Through the native ContentStudio API, this operation is `GET /workspaces` (base URL `https://api.contentstudio.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-workspaces.md) for the provider-specific parameters and requirements.

