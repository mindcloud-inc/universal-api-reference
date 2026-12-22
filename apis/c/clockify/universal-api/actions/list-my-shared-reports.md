# Clockify: List My Shared Reports

Lists your shared reports in Clockify.

```
POST https://connect.mindcloud.co/v2/universal/apps/clockify/actions/list-my-shared-reports/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Clockify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clockify/actions/list-my-shared-reports/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clockify/actions/list-my-shared-reports/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | number | no |  |
| `pageSize` | number | no |  |
| `sharedReportsFilter` | list | no | One of: `ALL`, `CREATED_BY_ME`, `SHARED_WITH_ME`. |
| `workspaceId` | list<string> | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "reports": [
        [
          {}
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `reports[]` | array<object> |  |
| `reports[].fixedDate` | boolean |  |
| `reports[].id` | string |  |
| `reports[].isPublic` | boolean |  |
| `reports[].link` | string |  |
| `reports[].name` | string |  |
| `reports[].reportAuthor` | string |  |
| `reports[].type` | string |  |
| `reports[].visibleToUserGroups[]` | array<object> |  |
| `reports[].visibleToUserGroups[].id` | string |  |
| `reports[].visibleToUserGroups[].name` | string |  |
| `reports[].visibleToUsers[]` | array<object> |  |
| `reports[].visibleToUsers[].id` | string |  |
| `reports[].visibleToUsers[].name` | string |  |

## Native endpoint

Through the native Clockify API, this operation is `GET workspaces/:workspaceId/shared-reports` (base URL `https://api.clockify.me/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-my-shared-reports.md) for the provider-specific parameters and requirements.

