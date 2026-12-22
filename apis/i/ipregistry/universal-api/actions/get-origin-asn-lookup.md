# Ipregistry: Get Origin ASN Lookup



```
POST https://connect.mindcloud.co/v2/universal/apps/ipregistry/actions/get-origin-asn-lookup/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ipregistry `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ipregistry/actions/get-origin-asn-lookup/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ipregistry/actions/get-origin-asn-lookup/run', {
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

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fields` | string | no | Optional response filter for origin ASN lookup results. Example: `name,location.country.code`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "allocated": "string",
      "asn": 1,
      "country_code": "string",
      "domain": "string",
      "name": "Ava Chen",
      "prefixes": {
        "ipv4": [
          {
            "cidr": "string",
            "country_code": "string",
            "network_name": "Ava Chen",
            "organization": "string",
            "registry": "string",
            "size": 1,
            "status": "string"
          }
        ],
        "ipv4_count": 1,
        "ipv6": [
          {
            "cidr": "string",
            "country_code": "string",
            "network_name": "Ava Chen",
            "organization": "string",
            "registry": "string",
            "size": 1,
            "status": "string"
          }
        ],
        "ipv6_count": 1
      },
      "registry": "string",
      "relationships": {
        "downstreams": [
          1
        ],
        "peers": [
          1
        ],
        "upstreams": [
          1
        ]
      },
      "type": "string",
      "updated": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allocated` | string |  |
| `asn` | number |  |
| `country_code` | string |  |
| `domain` | string |  |
| `name` | string |  |
| `prefixes` | object |  |
| `prefixes.ipv4` | array<object> |  |
| `prefixes.ipv4_count` | number |  |
| `prefixes.ipv4[]` | object |  |
| `prefixes.ipv4[].cidr` | string |  |
| `prefixes.ipv4[].country_code` | string |  |
| `prefixes.ipv4[].network_name` | string |  |
| `prefixes.ipv4[].organization` | string |  |
| `prefixes.ipv4[].registry` | string |  |
| `prefixes.ipv4[].size` | number |  |
| `prefixes.ipv4[].status` | string |  |
| `prefixes.ipv6` | array<object> |  |
| `prefixes.ipv6_count` | number |  |
| `prefixes.ipv6[]` | object |  |
| `prefixes.ipv6[].cidr` | string |  |
| `prefixes.ipv6[].country_code` | string |  |
| `prefixes.ipv6[].network_name` | string |  |
| `prefixes.ipv6[].organization` | string |  |
| `prefixes.ipv6[].registry` | string |  |
| `prefixes.ipv6[].size` | number |  |
| `prefixes.ipv6[].status` | string |  |
| `registry` | string |  |
| `relationships` | object |  |
| `relationships.downstreams` | array<number> |  |
| `relationships.downstreams[]` | number |  |
| `relationships.peers` | array<number> |  |
| `relationships.peers[]` | number |  |
| `relationships.upstreams` | array<number> |  |
| `relationships.upstreams[]` | number |  |
| `type` | string |  |
| `updated` | string |  |

## Native endpoint

Through the native Ipregistry API, this operation is `GET /AS` (base URL `https://api.ipregistry.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-origin-asn-lookup.md) for the provider-specific parameters and requirements.

