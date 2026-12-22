# Supabugs: Get Project

Retrieves current project details from Supabugs.

```
POST https://connect.mindcloud.co/v2/universal/apps/supabugs/actions/get-project/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Supabugs `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/supabugs/actions/get-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/supabugs/actions/get-project/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "archived": true,
      "clientCompanyName": "Ava Chen",
      "closedIssuesCount": 1,
      "code": "string",
      "contractNumber": "string",
      "description": "string",
      "endDate": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "issuesCount": 1,
      "name": "Ava Chen",
      "openIssuesCount": 1,
      "startDate": "2026-05-07T12:00:00.000Z",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean |  |
| `clientCompanyName` | string |  |
| `closedIssuesCount` | number |  |
| `code` | string |  |
| `contractNumber` | string |  |
| `description` | string |  |
| `endDate` | date |  |
| `id` | string |  |
| `issuesCount` | number |  |
| `name` | string |  |
| `openIssuesCount` | number |  |
| `startDate` | date |  |
| `status` | string |  |

## Native endpoint

Through the native Supabugs API, this operation is `GET /project` (base URL `https://api.supabugs.io/api/public/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-project.md) for the provider-specific parameters and requirements.

