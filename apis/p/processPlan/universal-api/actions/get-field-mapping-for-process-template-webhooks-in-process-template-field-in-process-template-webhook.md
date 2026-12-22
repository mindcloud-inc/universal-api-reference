# Process Plan: Get Field Mapping for Process Template Webhooks in Process Template Field in Process Template Webhook



```
POST https://connect.mindcloud.co/v2/universal/apps/processPlan/actions/get-field-mapping-for-process-template-webhooks-in-process-template-field-in-process-template-webhook/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Process Plan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/processPlan/actions/get-field-mapping-for-process-template-webhooks-in-process-template-field-in-process-template-webhook/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/processPlan/actions/get-field-mapping-for-process-template-webhooks-in-process-template-field-in-process-template-webhook/run', {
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
| `processTemplateFieldId` | string | no | Process template field ID. |
| `processTemplateWebhookId` | string | no | Process template webhook ID. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Process Plan API returns.

## Native endpoint

Through the native Process Plan API, this operation is `GET /process_template_webhook/:processTemplateWebhookId/process_template_field/:processTemplateFieldId/process_template_webhook/field_map` (base URL `https://apius0.processplan.com/api/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-field-mapping-for-process-template-webhooks-in-process-template-field-in-process-template-webhook.md) for the provider-specific parameters and requirements.

