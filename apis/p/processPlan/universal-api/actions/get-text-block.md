# Process Plan: Get Text Block



```
POST https://connect.mindcloud.co/v2/universal/apps/processPlan/actions/get-text-block/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Process Plan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/processPlan/actions/get-text-block/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/processPlan/actions/get-text-block/run', {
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
| `textBlockId` | string | no | Text block ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "tb_acc_id": "string",
      "tb_created_date_local": "2026-05-07T12:00:00.000Z",
      "tb_created_usr_id": "string",
      "tb_html": "string",
      "tb_id": "string",
      "tb_modified_date_local": "2026-05-07T12:00:00.000Z",
      "tb_modified_usr_id": "string",
      "tb_name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `tb_acc_id` | string |  |
| `tb_created_date_local` | date |  |
| `tb_created_usr_id` | string |  |
| `tb_html` | string |  |
| `tb_id` | string |  |
| `tb_modified_date_local` | date |  |
| `tb_modified_usr_id` | string |  |
| `tb_name` | string |  |

## Native endpoint

Through the native Process Plan API, this operation is `GET /text_block/:textBlockId` (base URL `https://apius0.processplan.com/api/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-text-block.md) for the provider-specific parameters and requirements.

