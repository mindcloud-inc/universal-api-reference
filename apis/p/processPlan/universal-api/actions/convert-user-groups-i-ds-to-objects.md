# Process Plan: Convert User Groups IDs to Objects



```
POST https://connect.mindcloud.co/v2/universal/apps/processPlan/actions/convert-user-groups-i-ds-to-objects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Process Plan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/processPlan/actions/convert-user-groups-i-ds-to-objects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/processPlan/actions/convert-user-groups-i-ds-to-objects/run', {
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
      "user_group_list": [
        {
          "ug_ac_batch_processing": true,
          "ug_ac_cancel_processes": true,
          "ug_ac_change_task_assignments": true,
          "ug_ac_create_process_templates": true,
          "ug_ac_edit_account_information": true,
          "ug_ac_edit_instance_diagrams": true,
          "ug_ac_edit_process_templates": true,
          "ug_ac_edit_subscription": true,
          "ug_ac_edit_users": true,
          "ug_ac_launch_processes": true,
          "ug_ac_restart_instance_tasks": true,
          "ug_ac_use_ai": true,
          "ug_ac_view_process_reports": true,
          "ug_acc_id": "string",
          "ug_created_date_local": "2026-05-07T12:00:00.000Z",
          "ug_created_usr_id": "string",
          "ug_icon_name": "Ava Chen",
          "ug_id": "string",
          "ug_modified_date_local": "2026-05-07T12:00:00.000Z",
          "ug_modified_usr_id": "string",
          "ug_name": "Ava Chen"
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
| `user_group_list[].ug_ac_batch_processing` | boolean |  |
| `user_group_list[].ug_ac_cancel_processes` | boolean |  |
| `user_group_list[].ug_ac_change_task_assignments` | boolean |  |
| `user_group_list[].ug_ac_create_process_templates` | boolean |  |
| `user_group_list[].ug_ac_edit_account_information` | boolean |  |
| `user_group_list[].ug_ac_edit_instance_diagrams` | boolean |  |
| `user_group_list[].ug_ac_edit_process_templates` | boolean |  |
| `user_group_list[].ug_ac_edit_subscription` | boolean |  |
| `user_group_list[].ug_ac_edit_users` | boolean |  |
| `user_group_list[].ug_ac_launch_processes` | boolean |  |
| `user_group_list[].ug_ac_restart_instance_tasks` | boolean |  |
| `user_group_list[].ug_ac_use_ai` | boolean |  |
| `user_group_list[].ug_ac_view_process_reports` | boolean |  |
| `user_group_list[].ug_acc_id` | string |  |
| `user_group_list[].ug_created_date_local` | date |  |
| `user_group_list[].ug_created_usr_id` | string |  |
| `user_group_list[].ug_icon_name` | string |  |
| `user_group_list[].ug_id` | string |  |
| `user_group_list[].ug_modified_date_local` | date |  |
| `user_group_list[].ug_modified_usr_id` | string |  |
| `user_group_list[].ug_name` | string |  |

## Native endpoint

Through the native Process Plan API, this operation is `POST /user_group/id_list/to_object/list` (base URL `https://apius0.processplan.com/api/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/convert-user-groups-i-ds-to-objects.md) for the provider-specific parameters and requirements.

