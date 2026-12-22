# Process Plan: List Work Schedules for Field Tokens in Process Template Header



```
POST https://connect.mindcloud.co/v2/universal/apps/processPlan/actions/list-work-schedules-for-field-tokens-in-process-template-header/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Process Plan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/processPlan/actions/list-work-schedules-for-field-tokens-in-process-template-header/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/processPlan/actions/list-work-schedules-for-field-tokens-in-process-template-header/run', {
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
| `processTemplateHeaderId` | string | no | Process template header ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "field_token_list": [
        {
          "display_text": "string",
          "field_token": "string",
          "is_advanced_token": true,
          "is_email_token": true,
          "is_html_token": true,
          "is_multi_row_field": true,
          "is_user_id_token": true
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
| `field_token_list[].display_text` | string |  |
| `field_token_list[].field_token` | string |  |
| `field_token_list[].is_advanced_token` | boolean |  |
| `field_token_list[].is_email_token` | boolean |  |
| `field_token_list[].is_html_token` | boolean |  |
| `field_token_list[].is_multi_row_field` | boolean |  |
| `field_token_list[].is_user_id_token` | boolean |  |

## Native endpoint

Through the native Process Plan API, this operation is `GET /process_template_header/:processTemplateHeaderId/field_token/and/work_schedule/list` (base URL `https://apius0.processplan.com/api/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-work-schedules-for-field-tokens-in-process-template-header.md) for the provider-specific parameters and requirements.

