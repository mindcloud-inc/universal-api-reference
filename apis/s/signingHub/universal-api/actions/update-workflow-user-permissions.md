# SigningHub: Update Workflow User Permissions

Updates workflow user permissions in SigningHub.

```
POST https://connect.mindcloud.co/v2/universal/apps/signingHub/actions/update-workflow-user-permissions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SigningHub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/signingHub/actions/update-workflow-user-permissions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "packageId": 1,
    "order": 1,
    "applyToAll": true
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/signingHub/actions/update-workflow-user-permissions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "packageId": 1,
      "order": 1,
      "applyToAll": true
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `packageId` | number | yes | The document package whose workflow permissions should be updated. |
| `order` | number | yes | The recipient order whose permissions should be updated. |
| `applyToAll` | boolean | yes | Whether to apply the permissions to all workflow users. |
| `permissions.print` | boolean | no | Whether the recipient can print the document. |
| `permissions.download` | boolean | no | Whether the recipient can download the document. |
| `permissions.addText` | boolean | no | Whether the recipient can add text fields. |
| `permissions.changeRecipients` | boolean | no | Whether the recipient can change remaining recipients. |
| `permissions.addAttachment` | boolean | no | Whether the recipient can add attachments. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native SigningHub API returns.

## Native endpoint

Through the native SigningHub API, this operation is `PUT /v4/packages/:packageId/workflow/:order/permissions` (base URL `https://api.signinghub.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-workflow-user-permissions.md) for the provider-specific parameters and requirements.

