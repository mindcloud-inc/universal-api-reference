# Persona: List Devices



```
POST https://connect.mindcloud.co/v2/universal/apps/persona/actions/list-devices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Persona `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/persona/actions/list-devices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "filterInquirySessionId": "iqse_ABC123"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/persona/actions/list-devices/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "filterInquirySessionId": "iqse_ABC123"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filterInquirySessionId` | string | yes | Filter devices by inquiry session ID Example: `iqse_ABC123`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Persona API returns.

## Native endpoint

Through the native Persona API, this operation is `GET /devices` (base URL `https://api.withpersona.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-devices.md) for the provider-specific parameters and requirements.

