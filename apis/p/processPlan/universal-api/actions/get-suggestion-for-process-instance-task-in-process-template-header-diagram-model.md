# Process Plan: Get Suggestion for Process Instance Task in Process Template Header Diagram Model



```
POST https://connect.mindcloud.co/v2/universal/apps/processPlan/actions/get-suggestion-for-process-instance-task-in-process-template-header-diagram-model/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Process Plan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/processPlan/actions/get-suggestion-for-process-instance-task-in-process-template-header-diagram-model/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/processPlan/actions/get-suggestion-for-process-instance-task-in-process-template-header-diagram-model/run', {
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
| `processTemplateHeaderId` | string | no | Process template header ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "process_diagram": {
        "linkDataArray": [
          {
            "from": "https://example.com",
            "loopBack": true,
            "to": "https://example.com"
          }
        ],
        "nodeDataArray": [
          {
            "attachmentExists": true,
            "automatedActionExists": true,
            "backgroundColor": "string",
            "cancelProcessExists": true,
            "category": "string",
            "checklistExists": true,
            "dateExists": true,
            "executionStatus": "string",
            "foregroundColor": "string",
            "isEditable": true,
            "isResponseAllowed": true,
            "key": "string",
            "manuallyStarted": true,
            "milestoneExists": true,
            "noPathValidation": true,
            "openInstanceTask": true,
            "openTemplateResponse": true,
            "openTemplateTask": true,
            "profilePictureURL": "https://example.com",
            "publicTask": true,
            "sourceID": "string",
            "status": "string",
            "subText": "string",
            "templateID": "string",
            "templateTaskID": "string",
            "text": "string"
          }
        ]
      },
      "process_template_header_obj": {
        "th_acc_id": "string",
        "th_created_date_local": "2026-05-07T12:00:00.000Z",
        "th_created_usr_id": "string",
        "th_deploy_version_changes": true,
        "th_display_start": true,
        "th_expire_public_instance_tokens": true,
        "th_icon_name": "Ava Chen",
        "th_id": "string",
        "th_instance_description_formula": "string",
        "th_launch_full_screen": true,
        "th_launch_id_list": [
          "string"
        ],
        "th_median_duration_seconds": 1,
        "th_median_time_seconds": 1,
        "th_modified_date_local": "2026-05-07T12:00:00.000Z",
        "th_modified_usr_id": "string",
        "th_modified_usr_obj": {
          "usr_email_address": "ava@example.com",
          "usr_first_name": "Ava",
          "usr_full_name": "Ava Chen",
          "usr_id": "string",
          "usr_last_name": "Chen",
          "usr_profile_pic_url": "https://example.com"
        },
        "th_name": "Ava Chen",
        "th_personal_task": true,
        "th_pg_id": "string",
        "th_pg_obj": {
          "pg_icon_name": "Ava Chen",
          "pg_id": "string",
          "pg_name": "Ava Chen"
        },
        "th_prevent_delete": true,
        "th_primary_dt_publish": true,
        "th_priority": 1,
        "th_send_launch_response_email": true,
        "th_start_tr_id": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `process_diagram.linkDataArray[].from` | string |  |
| `process_diagram.linkDataArray[].loopBack` | boolean |  |
| `process_diagram.linkDataArray[].to` | string |  |
| `process_diagram.nodeDataArray[].attachmentExists` | boolean |  |
| `process_diagram.nodeDataArray[].automatedActionExists` | boolean |  |
| `process_diagram.nodeDataArray[].backgroundColor` | string |  |
| `process_diagram.nodeDataArray[].cancelProcessExists` | boolean |  |
| `process_diagram.nodeDataArray[].category` | string |  |
| `process_diagram.nodeDataArray[].checklistExists` | boolean |  |
| `process_diagram.nodeDataArray[].dateExists` | boolean |  |
| `process_diagram.nodeDataArray[].executionStatus` | string |  |
| `process_diagram.nodeDataArray[].foregroundColor` | string |  |
| `process_diagram.nodeDataArray[].isEditable` | boolean |  |
| `process_diagram.nodeDataArray[].isResponseAllowed` | boolean |  |
| `process_diagram.nodeDataArray[].key` | string |  |
| `process_diagram.nodeDataArray[].manuallyStarted` | boolean |  |
| `process_diagram.nodeDataArray[].milestoneExists` | boolean |  |
| `process_diagram.nodeDataArray[].noPathValidation` | boolean |  |
| `process_diagram.nodeDataArray[].openInstanceTask` | boolean |  |
| `process_diagram.nodeDataArray[].openTemplateResponse` | boolean |  |
| `process_diagram.nodeDataArray[].openTemplateTask` | boolean |  |
| `process_diagram.nodeDataArray[].profilePictureURL` | string |  |
| `process_diagram.nodeDataArray[].publicTask` | boolean |  |
| `process_diagram.nodeDataArray[].sourceID` | string |  |
| `process_diagram.nodeDataArray[].status` | string |  |
| `process_diagram.nodeDataArray[].subText` | string |  |
| `process_diagram.nodeDataArray[].templateID` | string |  |
| `process_diagram.nodeDataArray[].templateTaskID` | string |  |
| `process_diagram.nodeDataArray[].text` | string |  |
| `process_template_header_obj.th_acc_id` | string |  |
| `process_template_header_obj.th_created_date_local` | date |  |
| `process_template_header_obj.th_created_usr_id` | string |  |
| `process_template_header_obj.th_deploy_version_changes` | boolean |  |
| `process_template_header_obj.th_display_start` | boolean |  |
| `process_template_header_obj.th_expire_public_instance_tokens` | boolean |  |
| `process_template_header_obj.th_icon_name` | string |  |
| `process_template_header_obj.th_id` | string |  |
| `process_template_header_obj.th_instance_description_formula` | string |  |
| `process_template_header_obj.th_launch_full_screen` | boolean |  |
| `process_template_header_obj.th_launch_id_list[]` | string |  |
| `process_template_header_obj.th_median_duration_seconds` | number |  |
| `process_template_header_obj.th_median_time_seconds` | number |  |
| `process_template_header_obj.th_modified_date_local` | date |  |
| `process_template_header_obj.th_modified_usr_id` | string |  |
| `process_template_header_obj.th_modified_usr_obj.usr_email_address` | string |  |
| `process_template_header_obj.th_modified_usr_obj.usr_first_name` | string |  |
| `process_template_header_obj.th_modified_usr_obj.usr_full_name` | string |  |
| `process_template_header_obj.th_modified_usr_obj.usr_id` | string |  |
| `process_template_header_obj.th_modified_usr_obj.usr_last_name` | string |  |
| `process_template_header_obj.th_modified_usr_obj.usr_profile_pic_url` | string |  |
| `process_template_header_obj.th_name` | string |  |
| `process_template_header_obj.th_personal_task` | boolean |  |
| `process_template_header_obj.th_pg_id` | string |  |
| `process_template_header_obj.th_pg_obj.pg_icon_name` | string |  |
| `process_template_header_obj.th_pg_obj.pg_id` | string |  |
| `process_template_header_obj.th_pg_obj.pg_name` | string |  |
| `process_template_header_obj.th_prevent_delete` | boolean |  |
| `process_template_header_obj.th_primary_dt_publish` | boolean |  |
| `process_template_header_obj.th_priority` | number |  |
| `process_template_header_obj.th_send_launch_response_email` | boolean |  |
| `process_template_header_obj.th_start_tr_id` | string |  |

## Native endpoint

Through the native Process Plan API, this operation is `GET /process_template_header/:processTemplateHeaderId/diagram_model/process_instance_task/:processInstanceTaskId/show_suggestion` (base URL `https://apius0.processplan.com/api/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-suggestion-for-process-instance-task-in-process-template-header-diagram-model.md) for the provider-specific parameters and requirements.

