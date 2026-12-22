# Documentum: Export Object Audit



```
POST https://connect.mindcloud.co/v2/universal/apps/documentum/actions/export-object-audit/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Documentum `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/documentum/actions/export-object-audit/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "repositoryName": "d2repo",
    "objectId": "090000018000abcd"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/documentum/actions/export-object-audit/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "repositoryName": "d2repo",
      "objectId": "090000018000abcd"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `repositoryName` | string | yes | Documentum repository name. Example: `d2repo`. |
| `objectId` | string | yes | Documentum object or workflow ID whose audit should be exported. Example: `090000018000abcd`. |
| `allVersions` | boolean | no | When true, export audit data for all versions. Defaults to true. Default: `true`. |
| `exportType` | string | no | Audit export file type. The documented value is XLSX. Default: `XLSX`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filter` | string | no | Optional audit filter expression. Example: `contains(event_name,'approve')`. |
| `fileName` | string | no | Optional custom audit export file name. Example: `audit-export.xlsx`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contentLength": 1,
      "contentType": "string",
      "exportType": "string",
      "fileName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contentLength` | number | Returned file content length. |
| `contentType` | string | Returned file content type. |
| `exportType` | string | Audit export format. |
| `fileName` | string | Audit export file name. |

## Native endpoint

Through the native Documentum API, this operation is `GET /repositories/{repositoryName}/objects/{objectId}/audit-export` (base URL `{{credentials.documentumRestBaseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/export-object-audit.md) for the provider-specific parameters and requirements.

