# Octanist: Update Lead

Updates an existing lead in Octanist.

```
POST https://connect.mindcloud.co/v2/universal/apps/octanist/actions/update-lead/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Octanist `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/octanist/actions/update-lead/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/octanist/actions/update-lead/run', {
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
| `id` | string | no | Lead ID to update. Highest-priority match key. Example: `lead_abc123`. |
| `email` | string | no | Lead email. Used as the second-priority match key when id is not provided. Example: `john@example.com`. |
| `phone` | string | no | Lead phone. Used as the third-priority match key when id and email are not provided. Example: `+15551234567`. |
| `status` | string | no | New lead status. Example: `won`. |
| `value` | number | no | Lead value. |
| `note` | string | no | Note to attach to the lead. |
| `lossReason` | string | no | Reason for loss when status is lost. Example: `Pricing mismatch`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Octanist API returns.

## Native endpoint

Through the native Octanist API, this operation is `PATCH /leads` (base URL `https://octanist.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-lead.md) for the provider-specific parameters and requirements.

