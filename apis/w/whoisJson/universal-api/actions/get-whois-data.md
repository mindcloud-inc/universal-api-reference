# WhoisJson: Get Whois Data

Retrieves WHOIS data for a domain from WhoisJson.

```
POST https://connect.mindcloud.co/v2/universal/apps/whoisJson/actions/get-whois-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WhoisJson `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/whoisJson/actions/get-whois-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/whoisJson/actions/get-whois-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domain": "example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | yes | Domain name to look up. Example: `example.com`. |
| `format` | string | no | Optional response format. WhoisJSON documents json and xml. Default: `json`. Example: `json`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "changed": "2026-05-07T12:00:00.000Z",
      "created": "2026-05-07T12:00:00.000Z",
      "expires": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "nameserver": [
        "Ava Chen"
      ],
      "registered": true,
      "registrar": {
        "name": "Ava Chen",
        "url": "https://example.com"
      },
      "status": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `changed` | date |  |
| `created` | date |  |
| `expires` | date |  |
| `name` | string |  |
| `nameserver[]` | string |  |
| `registered` | boolean |  |
| `registrar.name` | string |  |
| `registrar.url` | string |  |
| `status[]` | string |  |

## Native endpoint

Through the native WhoisJson API, this operation is `GET /whois` (base URL `https://whoisjson.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-whois-data.md) for the provider-specific parameters and requirements.

