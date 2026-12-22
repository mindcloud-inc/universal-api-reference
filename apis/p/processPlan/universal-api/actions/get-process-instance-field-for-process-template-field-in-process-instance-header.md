# Process Plan: Get Process Instance Field for Process Template Field in Process Instance Header



```
POST https://connect.mindcloud.co/v2/universal/apps/processPlan/actions/get-process-instance-field-for-process-template-field-in-process-instance-header/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Process Plan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/processPlan/actions/get-process-instance-field-for-process-template-field-in-process-instance-header/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/processPlan/actions/get-process-instance-field-for-process-template-field-in-process-instance-header/run', {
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
| `processInstanceHeaderId` | string | no | Process instance header ID. |
| `processTemplateFieldId` | string | no | Process template field ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "process_instance_field_obj": {
        "if_acc_id": "string",
        "if_created_date_local": "2026-05-07T12:00:00.000Z",
        "if_created_usr_id": "string",
        "if_id": "string",
        "if_ih_id": "string",
        "if_modified_date_local": "2026-05-07T12:00:00.000Z",
        "if_modified_usr_id": "string",
        "if_postback_on_change": true,
        "if_text": "string",
        "if_tf_id": "string",
        "if_tf_obj": {
          "tf_id": "string",
          "tf_name": "Ava Chen",
          "tf_required": true,
          "tf_type": 1
        },
        "if_th_id": "string",
        "if_ui_hide": true,
        "if_ui_read_only": true,
        "if_ui_required": true,
        "if_value": "string",
        "if_value_numeric": 1
      },
      "process_instance_header_obj": {
        "ih_acc_id": "string",
        "ih_actual_duration_seconds": 1,
        "ih_actual_time_seconds": 1,
        "ih_apply_version_changes": true,
        "ih_created_date_local": "2026-05-07T12:00:00.000Z",
        "ih_created_usr_id": "string",
        "ih_created_usr_obj": {
          "usr_email_address": "ava@example.com",
          "usr_first_name": "Ava",
          "usr_full_name": "Ava Chen",
          "usr_id": "string",
          "usr_last_name": "Chen",
          "usr_profile_pic_url": "https://example.com"
        },
        "ih_favorable_rating": 1,
        "ih_id": "string",
        "ih_instance_description": "string",
        "ih_modified_date_local": "2026-05-07T12:00:00.000Z",
        "ih_modified_usr_id": "string",
        "ih_pending_it_id": "string",
        "ih_pending_it_obj": {
          "it_assigned_name": "Ava Chen",
          "it_assigned_ug_id": "string",
          "it_assigned_ug_obj": {
            "ug_id": "string",
            "ug_name": "Ava Chen"
          },
          "it_assigned_usr_id": "string",
          "it_assigned_usr_obj": {
            "usr_email_address": "ava@example.com",
            "usr_first_name": "Ava",
            "usr_full_name": "Ava Chen",
            "usr_id": "string",
            "usr_last_name": "Chen",
            "usr_profile_pic_url": "https://example.com"
          },
          "it_id": "string",
          "it_ih_id": "string",
          "it_name": "Ava Chen",
          "it_notes": "string",
          "it_tag_text": "string",
          "it_tt_id": "string"
        },
        "ih_personal_task": true,
        "ih_primary_dt_published": true,
        "ih_progress_date_local": "2026-05-07T12:00:00.000Z",
        "ih_progress_percentage": 1,
        "ih_progress_usr_id": "string",
        "ih_test_mode": true,
        "ih_th_id": "string",
        "ih_th_obj": {
          "th_icon_name": "Ava Chen",
          "th_id": "string",
          "th_name": "Ava Chen",
          "th_pg_obj": {
            "pg_icon_name": "Ava Chen",
            "pg_id": "string",
            "pg_name": "Ava Chen"
          }
        }
      },
      "process_template_field_obj": {
        "tf_acc_id": "string",
        "tf_calculate_type": 1,
        "tf_created_date_local": "2026-05-07T12:00:00.000Z",
        "tf_created_usr_id": "string",
        "tf_display_at_start": true,
        "tf_fl_analysis_type": 1,
        "tf_format_type": 1,
        "tf_id": "string",
        "tf_modified_date_local": "2026-05-07T12:00:00.000Z",
        "tf_modified_usr_id": "string",
        "tf_name": "Ava Chen",
        "tf_public_read_only": true,
        "tf_read_only": true,
        "tf_required": true,
        "tf_required_on_x": true,
        "tf_secure": true,
        "tf_share_with_parent": true,
        "tf_sort_num": 1,
        "tf_th_id": "string",
        "tf_type": 1,
        "tf_unique": true,
        "tf_value_formula": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `process_instance_field_obj.if_acc_id` | string |  |
| `process_instance_field_obj.if_created_date_local` | date |  |
| `process_instance_field_obj.if_created_usr_id` | string |  |
| `process_instance_field_obj.if_id` | string |  |
| `process_instance_field_obj.if_ih_id` | string |  |
| `process_instance_field_obj.if_modified_date_local` | date |  |
| `process_instance_field_obj.if_modified_usr_id` | string |  |
| `process_instance_field_obj.if_postback_on_change` | boolean |  |
| `process_instance_field_obj.if_text` | string |  |
| `process_instance_field_obj.if_tf_id` | string |  |
| `process_instance_field_obj.if_tf_obj.tf_id` | string |  |
| `process_instance_field_obj.if_tf_obj.tf_name` | string |  |
| `process_instance_field_obj.if_tf_obj.tf_required` | boolean |  |
| `process_instance_field_obj.if_tf_obj.tf_type` | number |  |
| `process_instance_field_obj.if_th_id` | string |  |
| `process_instance_field_obj.if_ui_hide` | boolean |  |
| `process_instance_field_obj.if_ui_read_only` | boolean |  |
| `process_instance_field_obj.if_ui_required` | boolean |  |
| `process_instance_field_obj.if_value` | string |  |
| `process_instance_field_obj.if_value_numeric` | number |  |
| `process_instance_header_obj.ih_acc_id` | string |  |
| `process_instance_header_obj.ih_actual_duration_seconds` | number |  |
| `process_instance_header_obj.ih_actual_time_seconds` | number |  |
| `process_instance_header_obj.ih_apply_version_changes` | boolean |  |
| `process_instance_header_obj.ih_created_date_local` | date |  |
| `process_instance_header_obj.ih_created_usr_id` | string |  |
| `process_instance_header_obj.ih_created_usr_obj.usr_email_address` | string |  |
| `process_instance_header_obj.ih_created_usr_obj.usr_first_name` | string |  |
| `process_instance_header_obj.ih_created_usr_obj.usr_full_name` | string |  |
| `process_instance_header_obj.ih_created_usr_obj.usr_id` | string |  |
| `process_instance_header_obj.ih_created_usr_obj.usr_last_name` | string |  |
| `process_instance_header_obj.ih_created_usr_obj.usr_profile_pic_url` | string |  |
| `process_instance_header_obj.ih_favorable_rating` | number |  |
| `process_instance_header_obj.ih_id` | string |  |
| `process_instance_header_obj.ih_instance_description` | string |  |
| `process_instance_header_obj.ih_modified_date_local` | date |  |
| `process_instance_header_obj.ih_modified_usr_id` | string |  |
| `process_instance_header_obj.ih_pending_it_id` | string |  |
| `process_instance_header_obj.ih_pending_it_obj.it_assigned_name` | string |  |
| `process_instance_header_obj.ih_pending_it_obj.it_assigned_ug_id` | string |  |
| `process_instance_header_obj.ih_pending_it_obj.it_assigned_ug_obj.ug_id` | string |  |
| `process_instance_header_obj.ih_pending_it_obj.it_assigned_ug_obj.ug_name` | string |  |
| `process_instance_header_obj.ih_pending_it_obj.it_assigned_usr_id` | string |  |
| `process_instance_header_obj.ih_pending_it_obj.it_assigned_usr_obj.usr_email_address` | string |  |
| `process_instance_header_obj.ih_pending_it_obj.it_assigned_usr_obj.usr_first_name` | string |  |
| `process_instance_header_obj.ih_pending_it_obj.it_assigned_usr_obj.usr_full_name` | string |  |
| `process_instance_header_obj.ih_pending_it_obj.it_assigned_usr_obj.usr_id` | string |  |
| `process_instance_header_obj.ih_pending_it_obj.it_assigned_usr_obj.usr_last_name` | string |  |
| `process_instance_header_obj.ih_pending_it_obj.it_assigned_usr_obj.usr_profile_pic_url` | string |  |
| `process_instance_header_obj.ih_pending_it_obj.it_id` | string |  |
| `process_instance_header_obj.ih_pending_it_obj.it_ih_id` | string |  |
| `process_instance_header_obj.ih_pending_it_obj.it_name` | string |  |
| `process_instance_header_obj.ih_pending_it_obj.it_notes` | string |  |
| `process_instance_header_obj.ih_pending_it_obj.it_tag_text` | string |  |
| `process_instance_header_obj.ih_pending_it_obj.it_tt_id` | string |  |
| `process_instance_header_obj.ih_personal_task` | boolean |  |
| `process_instance_header_obj.ih_primary_dt_published` | boolean |  |
| `process_instance_header_obj.ih_progress_date_local` | date |  |
| `process_instance_header_obj.ih_progress_percentage` | number |  |
| `process_instance_header_obj.ih_progress_usr_id` | string |  |
| `process_instance_header_obj.ih_test_mode` | boolean |  |
| `process_instance_header_obj.ih_th_id` | string |  |
| `process_instance_header_obj.ih_th_obj.th_icon_name` | string |  |
| `process_instance_header_obj.ih_th_obj.th_id` | string |  |
| `process_instance_header_obj.ih_th_obj.th_name` | string |  |
| `process_instance_header_obj.ih_th_obj.th_pg_obj.pg_icon_name` | string |  |
| `process_instance_header_obj.ih_th_obj.th_pg_obj.pg_id` | string |  |
| `process_instance_header_obj.ih_th_obj.th_pg_obj.pg_name` | string |  |
| `process_template_field_obj.tf_acc_id` | string |  |
| `process_template_field_obj.tf_calculate_type` | number |  |
| `process_template_field_obj.tf_created_date_local` | date |  |
| `process_template_field_obj.tf_created_usr_id` | string |  |
| `process_template_field_obj.tf_display_at_start` | boolean |  |
| `process_template_field_obj.tf_fl_analysis_type` | number |  |
| `process_template_field_obj.tf_format_type` | number |  |
| `process_template_field_obj.tf_id` | string |  |
| `process_template_field_obj.tf_modified_date_local` | date |  |
| `process_template_field_obj.tf_modified_usr_id` | string |  |
| `process_template_field_obj.tf_name` | string |  |
| `process_template_field_obj.tf_public_read_only` | boolean |  |
| `process_template_field_obj.tf_read_only` | boolean |  |
| `process_template_field_obj.tf_required` | boolean |  |
| `process_template_field_obj.tf_required_on_x` | boolean |  |
| `process_template_field_obj.tf_secure` | boolean |  |
| `process_template_field_obj.tf_share_with_parent` | boolean |  |
| `process_template_field_obj.tf_sort_num` | number |  |
| `process_template_field_obj.tf_th_id` | string |  |
| `process_template_field_obj.tf_type` | number |  |
| `process_template_field_obj.tf_unique` | boolean |  |
| `process_template_field_obj.tf_value_formula` | string |  |

## Native endpoint

Through the native Process Plan API, this operation is `GET /process_instance_header/:processInstanceHeaderId/process_template_field/:processTemplateFieldId/process_instance_field` (base URL `https://apius0.processplan.com/api/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-process-instance-field-for-process-template-field-in-process-instance-header.md) for the provider-specific parameters and requirements.

