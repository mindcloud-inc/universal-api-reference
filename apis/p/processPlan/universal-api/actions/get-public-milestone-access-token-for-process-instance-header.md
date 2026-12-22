# Process Plan: Get Public Milestone Access Token for Process Instance Header



```
POST https://connect.mindcloud.co/v2/universal/apps/processPlan/actions/get-public-milestone-access-token-for-process-instance-header/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Process Plan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/processPlan/actions/get-public-milestone-access-token-for-process-instance-header/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/processPlan/actions/get-public-milestone-access-token-for-process-instance-header/run', {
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
      "token_obj": {
        "tkn_acc_id": "string",
        "tkn_expire_date_local": "2026-05-07T12:00:00.000Z",
        "tkn_id": "string",
        "tkn_running_in_background_job": true,
        "tkn_type": 1,
        "tkn_usr_id": "string"
      }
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
| `token_obj.tkn_acc_id` | string |  |
| `token_obj.tkn_expire_date_local` | date |  |
| `token_obj.tkn_id` | string |  |
| `token_obj.tkn_running_in_background_job` | boolean |  |
| `token_obj.tkn_type` | number |  |
| `token_obj.tkn_usr_id` | string |  |

## Native endpoint

Through the native Process Plan API, this operation is `GET /process_instance_header/:processInstanceHeaderId/public_milestone_access_token` (base URL `https://apius0.processplan.com/api/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-public-milestone-access-token-for-process-instance-header.md) for the provider-specific parameters and requirements.

