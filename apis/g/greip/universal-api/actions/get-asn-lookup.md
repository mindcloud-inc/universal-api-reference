# Greip - Fraud Prevention: Get ASN Lookup

Retrieves ASN lookup data from Greip.

```
POST https://connect.mindcloud.co/v2/universal/apps/greip/actions/get-asn-lookup/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Greip - Fraud Prevention `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/greip/actions/get-asn-lookup/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "asn": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/greip/actions/get-asn-lookup/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "asn": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `asn` | string | yes | The autonomous system number to look up, such as AS6167 or 6167. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "asn": "string",
      "country": "string",
      "created": "string",
      "domain": "string",
      "email": "ava@example.com",
      "name": "Ava Chen",
      "org": "string",
      "phone": "string",
      "prefixes": {},
      "registry": "string",
      "status": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `asn` | string |  |
| `country` | string |  |
| `created` | string |  |
| `domain` | string |  |
| `email` | string |  |
| `name` | string |  |
| `org` | string |  |
| `phone` | string |  |
| `prefixes` | object |  |
| `registry` | string |  |
| `status` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Greip - Fraud Prevention API, this operation is `GET /lookup/asn` (base URL `https://greipapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-asn-lookup.md) for the provider-specific parameters and requirements.

