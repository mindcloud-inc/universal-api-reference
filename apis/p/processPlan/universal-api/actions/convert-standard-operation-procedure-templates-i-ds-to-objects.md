# Process Plan: Convert Standard Operation Procedure Templates IDs to Objects



```
POST https://connect.mindcloud.co/v2/universal/apps/processPlan/actions/convert-standard-operation-procedure-templates-i-ds-to-objects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Process Plan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/processPlan/actions/convert-standard-operation-procedure-templates-i-ds-to-objects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/processPlan/actions/convert-standard-operation-procedure-templates-i-ds-to-objects/run', {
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
      "result_list": [
        {
          "developer_message": "string",
          "message_number": 1,
          "user_message": "string"
        }
      ],
      "sop_template_list": [
        {
          "sop_acc_id": "string",
          "sop_created_date_local": "2026-05-07T12:00:00.000Z",
          "sop_created_usr_id": "string",
          "sop_html": "string",
          "sop_id": "string",
          "sop_modified_date_local": "2026-05-07T12:00:00.000Z",
          "sop_modified_usr_id": "string",
          "sop_name": "Ava Chen"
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
| `result_list[].developer_message` | string |  |
| `result_list[].message_number` | number |  |
| `result_list[].user_message` | string |  |
| `sop_template_list[].sop_acc_id` | string |  |
| `sop_template_list[].sop_created_date_local` | date |  |
| `sop_template_list[].sop_created_usr_id` | string |  |
| `sop_template_list[].sop_html` | string |  |
| `sop_template_list[].sop_id` | string |  |
| `sop_template_list[].sop_modified_date_local` | date |  |
| `sop_template_list[].sop_modified_usr_id` | string |  |
| `sop_template_list[].sop_name` | string |  |

## Native endpoint

Through the native Process Plan API, this operation is `POST /sop_template/id_list/to_object/list` (base URL `https://apius0.processplan.com/api/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/convert-standard-operation-procedure-templates-i-ds-to-objects.md) for the provider-specific parameters and requirements.

