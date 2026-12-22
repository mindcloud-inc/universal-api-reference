# UpGuard: List Vendor Domains

Retrieves domains for a monitored vendor in UpGuard.

```
POST https://connect.mindcloud.co/v2/universal/apps/upGuard/actions/list-vendor-domains/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a UpGuard `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/upGuard/actions/list-vendor-domains/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "vendorPrimaryHostname": "Ava Chen"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/upGuard/actions/list-vendor-domains/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "vendorPrimaryHostname": "Ava Chen"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `vendorPrimaryHostname` | string | yes | The primary hostname of the vendor to list domains for. |
| `active` | boolean | no | Include active domains. Default: `true`. |
| `inactive` | boolean | no | Include inactive domains. Default: `true`. |
| `labels[]` | array<string> | no | Filter domains by the provided labels. Accepts multiple values in one string, delimited by `,`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "domains": [
        {
          "active": true,
          "hostname": "Ava Chen",
          "primaryDomain": true
        }
      ],
      "nextPageToken": "string",
      "totalResults": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `domains[].active` | boolean |  |
| `domains[].hostname` | string |  |
| `domains[].primaryDomain` | boolean |  |
| `nextPageToken` | string |  |
| `totalResults` | number |  |

## Native endpoint

Through the native UpGuard API, this operation is `GET /vendor/domains` (base URL `https://cyber-risk.upguard.com/api/public`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-vendor-domains.md) for the provider-specific parameters and requirements.

