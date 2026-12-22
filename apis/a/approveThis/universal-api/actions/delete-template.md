# ApproveThis: Delete Template

Deletes an approval template from ApproveThis by slug.

```
POST https://connect.mindcloud.co/v2/universal/apps/approveThis/actions/delete-template/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ApproveThis `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/approveThis/actions/delete-template/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "template": "mindcloud-template-probe"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/approveThis/actions/delete-template/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "template": "mindcloud-template-probe"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `template` | string | yes | The template slug. Example: `mindcloud-template-probe`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native ApproveThis API returns.

## Native endpoint

Through the native ApproveThis API, this operation is `DELETE /templates/:template` (base URL `https://app.approvethis.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-template.md) for the provider-specific parameters and requirements.

