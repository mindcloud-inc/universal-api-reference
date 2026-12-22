# Vercel: Get Domain Config

Retrieves a domain configuration from Vercel.

```
POST https://connect.mindcloud.co/v2/universal/apps/vercel/actions/get-domain-config/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vercel `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vercel/actions/get-domain-config/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vercel/actions/get-domain-config/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `domain` | string | yes | The domain name to inspect configuration for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "configuredBy": "string",
      "misconfigured": true,
      "nameservers": [
        "Ava Chen"
      ],
      "recommendedCNAME": [
        {}
      ],
      "recommendedIPv4": [
        {}
      ],
      "serviceType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `configuredBy` | string |  |
| `misconfigured` | boolean |  |
| `nameservers` | array<string> |  |
| `recommendedCNAME` | array<object> |  |
| `recommendedIPv4` | array<object> |  |
| `serviceType` | string |  |

## Native endpoint

Through the native Vercel API, this operation is `GET /v6/domains/:domain/config` (base URL `https://api.vercel.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-domain-config.md) for the provider-specific parameters and requirements.

