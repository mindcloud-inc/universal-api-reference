# Zoho Analytics: List Workspaces

Retrieves accessible workspaces from Zoho Analytics.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoAnalytics/actions/list-workspaces/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Analytics `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoAnalytics/actions/list-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoAnalytics/actions/list-workspaces/run', {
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
      "data": {
        "ownedWorkspaces": [
          {
            "createdBy": "string",
            "createdTime": "string",
            "isDefault": true,
            "orgId": "string",
            "workspaceDesc": "string",
            "workspaceId": "string",
            "workspaceName": "Ava Chen"
          }
        ]
      },
      "status": "string",
      "summary": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.ownedWorkspaces[].createdBy` | string |  |
| `data.ownedWorkspaces[].createdTime` | string |  |
| `data.ownedWorkspaces[].isDefault` | boolean |  |
| `data.ownedWorkspaces[].orgId` | string |  |
| `data.ownedWorkspaces[].workspaceDesc` | string |  |
| `data.ownedWorkspaces[].workspaceId` | string |  |
| `data.ownedWorkspaces[].workspaceName` | string |  |
| `status` | string |  |
| `summary` | string |  |

## Native endpoint

Through the native Zoho Analytics API, this operation is `GET /workspaces` (base URL `https://analyticsapi.zoho.com/restapi/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-workspaces.md) for the provider-specific parameters and requirements.

