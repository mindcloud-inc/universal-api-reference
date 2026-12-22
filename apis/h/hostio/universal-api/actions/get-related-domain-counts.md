# Host.io: Get Related Domain Counts

Retrieves related domain counts from Host.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/hostio/actions/get-related-domain-counts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Host.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hostio/actions/get-related-domain-counts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "google.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hostio/actions/get-related-domain-counts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domain": "google.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | yes | Domain to retrieve related-domain counts for. Default: `google.com`. Example: `google.com`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "asn": [
        {}
      ],
      "backlinks": [
        {}
      ],
      "ip": [
        {}
      ],
      "mx": [
        {}
      ],
      "ns": [
        {}
      ],
      "redirects": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `asn` | array<object> | ASN values and counts. |
| `backlinks` | array<object> | Backlink target values and counts. |
| `ip` | array<object> | Related IP values and counts. |
| `mx` | array<object> | MX values and counts. |
| `ns` | array<object> | NS values and counts. |
| `redirects` | array<object> | Redirect target values and counts. |

## Native endpoint

Through the native Host.io API, this operation is `GET /related/:domain` (base URL `https://host.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-related-domain-counts.md) for the provider-specific parameters and requirements.

