# Unbounce: Delete Page Lead

Deletes a specific lead from an Unbounce page.

```
POST https://connect.mindcloud.co/v2/universal/apps/unbounce/actions/delete-page-lead/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Unbounce `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/unbounce/actions/delete-page-lead/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "lead_id": "string",
    "page_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/unbounce/actions/delete-page-lead/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "lead_id": "string",
      "page_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `lead_id` | string | yes | Unbounce lead ID. |
| `page_id` | string | yes | Unbounce page ID. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Unbounce API returns.

## Native endpoint

Through the native Unbounce API, this operation is `DELETE /pages/:page_id/leads/:lead_id` (base URL `https://api.unbounce.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-page-lead.md) for the provider-specific parameters and requirements.

