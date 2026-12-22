# Process Plan: Get Process Template Group



```
POST https://connect.mindcloud.co/v2/universal/apps/processPlan/actions/get-process-template-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Process Plan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/processPlan/actions/get-process-template-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/processPlan/actions/get-process-template-group/run', {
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
| `processTemplateGroupId` | string | no | Process template group ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "pg_acc_id": "string",
      "pg_created_date_local": "2026-05-07T12:00:00.000Z",
      "pg_created_usr_id": "string",
      "pg_icon_name": "Ava Chen",
      "pg_id": "string",
      "pg_modified_date_local": "2026-05-07T12:00:00.000Z",
      "pg_modified_usr_id": "string",
      "pg_name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `pg_acc_id` | string |  |
| `pg_created_date_local` | date |  |
| `pg_created_usr_id` | string |  |
| `pg_icon_name` | string |  |
| `pg_id` | string |  |
| `pg_modified_date_local` | date |  |
| `pg_modified_usr_id` | string |  |
| `pg_name` | string |  |

## Native endpoint

Through the native Process Plan API, this operation is `GET /process_template_group/:processTemplateGroupId` (base URL `https://apius0.processplan.com/api/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-process-template-group.md) for the provider-specific parameters and requirements.

