# BigMailer: Get Contact Batch Status

Retrieves the status of a contact batch from a BigMailer brand.

```
POST https://connect.mindcloud.co/v2/universal/apps/bigMailer/actions/get-contact-batch-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BigMailer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bigMailer/actions/get-contact-batch-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "brandId": "string",
    "batchId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bigMailer/actions/get-contact-batch-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "brandId": "string",
      "batchId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `brandId` | string | yes | ID of the brand that owns the contact batch. |
| `batchId` | string | yes | ID of the contact batch. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native BigMailer API returns.

## Native endpoint

Through the native BigMailer API, this operation is `GET /brands/:brand_id/contacts/batches/:batch_id` (base URL `https://api.bigmailer.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contact-batch-status.md) for the provider-specific parameters and requirements.

