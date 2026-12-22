# DNSFilter: Get Domain Note



```
POST https://connect.mindcloud.co/v2/universal/apps/dNSFilter/actions/get-domain-note/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DNSFilter `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dNSFilter/actions/get-domain-note/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "resource": "string",
    "id": 1,
    "domain": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dNSFilter/actions/get-domain-note/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "resource": "string",
      "id": 1,
      "domain": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `resource` | string | yes | Valid resources: policies, msps or organizations |
| `id` | number | yes | Resource ID |
| `domain` | string | yes | Domain |

## Response

```json
{
  "success": true,
  "data": [
    {
      "allow_notes": {},
      "block_notes": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allow_notes` | object |  |
| `block_notes` | object |  |

## Native endpoint

Through the native DNSFilter API, this operation is `GET /v1/notes/:resource/:id/:domain` (base URL `https://api.dnsfilter.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-domain-note.md) for the provider-specific parameters and requirements.

