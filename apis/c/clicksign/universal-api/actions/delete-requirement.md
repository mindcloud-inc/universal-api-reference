# Clicksign: Delete Requirement

Deletes an existing requirement from Clicksign.

```
POST https://connect.mindcloud.co/v2/universal/apps/clicksign/actions/delete-requirement/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Clicksign `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clicksign/actions/delete-requirement/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "envelopeId": "string",
    "requirementId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clicksign/actions/delete-requirement/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "envelopeId": "string",
      "requirementId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `envelopeId` | string | yes | The UUID of the envelope. |
| `requirementId` | string | yes | The UUID of the requirement. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Clicksign API returns.

## Native endpoint

Through the native Clicksign API, this operation is `DELETE /envelopes/:envelope_id/requirements/:requirement_id` (base URL `https://app.clicksign.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-requirement.md) for the provider-specific parameters and requirements.

