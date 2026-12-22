# DitLead: Check Mailbox DKIM



```
POST https://connect.mindcloud.co/v2/universal/apps/ditLead/actions/check-mailbox-dkim/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DitLead `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ditLead/actions/check-mailbox-dkim/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "string",
    "selector": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ditLead/actions/check-mailbox-dkim/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domain": "string",
      "domain": "string",
      "selector": "string",
      "selector": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | yes |  |
| `domain` | string | yes | Domain to verify DKIM for. |
| `selector` | string | yes |  |
| `selector` | string | yes | DKIM selector to verify. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "hasDkim": true,
        "isValid": true,
        "record": "string"
      },
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.hasDkim` | boolean |  |
| `data.isValid` | boolean |  |
| `data.record` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native DitLead API, this operation is `POST /v1/mailbox/check-dkim` (base URL `https://api.ditlead.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-mailbox-dkim.md) for the provider-specific parameters and requirements.

