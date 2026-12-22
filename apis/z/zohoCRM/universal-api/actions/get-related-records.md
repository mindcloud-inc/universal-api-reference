# Zoho CRM: Get Related Records

Retrieves related records for a Zoho CRM record.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoCRM/actions/get-related-records/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho CRM `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoCRM/actions/get-related-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "moduleApiName": "Leads",
    "recordId": "7323083000000731821",
    "relatedListApiName": "Notes",
    "fields": "Owner,Parent_Id,Note_Title,Note_Content,Created_Time"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoCRM/actions/get-related-records/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "moduleApiName": "Leads",
      "recordId": "7323083000000731821",
      "relatedListApiName": "Notes",
      "fields": "Owner,Parent_Id,Note_Title,Note_Content,Created_Time"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `moduleApiName` | string | yes | Parent module API name. Example: `Leads`. |
| `recordId` | string | yes | Parent record ID. Example: `7323083000000731821`. |
| `relatedListApiName` | string | yes | Related list API name. Example: `Notes`. |
| `fields` | string | yes | Comma-separated related-record fields to return. Example: `Owner,Parent_Id,Note_Title,Note_Content,Created_Time`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ids` | string | no | Comma-separated related record IDs to fetch. Example: `5725767000004693001,5725767000004693002`. |
| `converted` | boolean | no | Return only converted related records when supported. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdTime": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "noteContent": "string",
      "noteTitle": "string",
      "parentId": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdTime` | date | Record creation timestamp. |
| `id` | string | Related record ID. |
| `noteContent` | string | Related note content when the related list is Notes. |
| `noteTitle` | string | Related note title when the related list is Notes. |
| `parentId` | object | Parent record reference. |

## Native endpoint

Through the native Zoho CRM API, this operation is `GET /:module_api_name/:record_id/:related_list_api_name` (base URL `{{credentials.accessTokenRequest.api_domain}}/crm/v8`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-related-records.md) for the provider-specific parameters and requirements.

