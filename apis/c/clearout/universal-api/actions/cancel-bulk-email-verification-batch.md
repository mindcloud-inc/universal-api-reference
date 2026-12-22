# Clearout: Cancel Bulk Email Verification Batch

Cancels a running bulk email verification batch in Clearout.

```
POST https://connect.mindcloud.co/v2/universal/apps/clearout/actions/cancel-bulk-email-verification-batch/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Clearout `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clearout/actions/cancel-bulk-email-verification-batch/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "listId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clearout/actions/cancel-bulk-email-verification-batch/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "listId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `listId` | string | yes | Pass the value of bulk list_id property from response object |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdOn": "string",
      "name": "Ava Chen",
      "source": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdOn` | string |  |
| `name` | string |  |
| `source` | string |  |

## Native endpoint

Through the native Clearout API, this operation is `POST /email_verify/list/cancel` (base URL `https://api.clearout.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/cancel-bulk-email-verification-batch.md) for the provider-specific parameters and requirements.

