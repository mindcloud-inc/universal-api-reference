# Zoho Analytics: List Folders

Retrieves folders from a Zoho Analytics workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoAnalytics/actions/list-folders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Analytics `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoAnalytics/actions/list-folders/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoAnalytics/actions/list-folders/run', {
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
| `workspaceId` | string | yes | ID of the workspace whose folders should be listed. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "folders": [
          {
            "folderDesc": "string",
            "folderId": "string",
            "folderIndex": 1,
            "folderName": "Ava Chen",
            "isDefault": true,
            "parentFolderId": "string"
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
| `data.folders[].folderDesc` | string |  |
| `data.folders[].folderId` | string |  |
| `data.folders[].folderIndex` | number |  |
| `data.folders[].folderName` | string |  |
| `data.folders[].isDefault` | boolean |  |
| `data.folders[].parentFolderId` | string |  |
| `status` | string |  |
| `summary` | string |  |

## Native endpoint

Through the native Zoho Analytics API, this operation is `GET /workspaces/[:workspace-id]/folders` (base URL `https://analyticsapi.zoho.com/restapi/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-folders.md) for the provider-specific parameters and requirements.

