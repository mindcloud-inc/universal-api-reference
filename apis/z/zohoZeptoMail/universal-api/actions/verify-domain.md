# Zoho ZeptoMail: Verify Domain

Verifies an existing domain in Zoho ZeptoMail.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoZeptoMail/actions/verify-domain/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho ZeptoMail `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoZeptoMail/actions/verify-domain/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domainKey": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoZeptoMail/actions/verify-domain/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domainKey": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domainKey` | string | yes | Domain key from ZeptoMail. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "domain_key": "string",
        "domain_name": "Ava Chen",
        "status": "string",
        "verification": "string",
        "verified": true
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.domain_key` | string |  |
| `data.domain_name` | string |  |
| `data.status` | string |  |
| `data.verification` | string |  |
| `data.verified` | boolean |  |

## Native endpoint

Through the native Zoho ZeptoMail API, this operation is `PUT domains/:domainKey/verify` (base URL `https://api.zeptomail.com/v1.1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/verify-domain.md) for the provider-specific parameters and requirements.

