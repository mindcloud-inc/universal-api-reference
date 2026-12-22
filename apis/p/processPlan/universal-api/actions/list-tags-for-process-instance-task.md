# Process Plan: List Tags for Process Instance Task



```
POST https://connect.mindcloud.co/v2/universal/apps/processPlan/actions/list-tags-for-process-instance-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Process Plan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/processPlan/actions/list-tags-for-process-instance-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/processPlan/actions/list-tags-for-process-instance-task/run', {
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
| `processInstanceTaskId` | string | no | Process instance task ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "tag_list": [
        {
          "tag_acc_id": "string",
          "tag_acc_level": true,
          "tag_back_color": "string",
          "tag_created_date_local": "2026-05-07T12:00:00.000Z",
          "tag_created_usr_id": "string",
          "tag_fore_color": "string",
          "tag_id": "string",
          "tag_modified_date_local": "2026-05-07T12:00:00.000Z",
          "tag_modified_usr_id": "string",
          "tag_name": "Ava Chen"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `tag_list[].tag_acc_id` | string |  |
| `tag_list[].tag_acc_level` | boolean |  |
| `tag_list[].tag_back_color` | string |  |
| `tag_list[].tag_created_date_local` | date |  |
| `tag_list[].tag_created_usr_id` | string |  |
| `tag_list[].tag_fore_color` | string |  |
| `tag_list[].tag_id` | string |  |
| `tag_list[].tag_modified_date_local` | date |  |
| `tag_list[].tag_modified_usr_id` | string |  |
| `tag_list[].tag_name` | string |  |

## Native endpoint

Through the native Process Plan API, this operation is `GET /process_instance_task/:processInstanceTaskId/tag/list` (base URL `https://apius0.processplan.com/api/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-tags-for-process-instance-task.md) for the provider-specific parameters and requirements.

