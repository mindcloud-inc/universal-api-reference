# Walmart: Get Supported Carrier Package Types

Retrieves supported package types for a selected carrier.

```
POST https://connect.mindcloud.co/v2/universal/apps/walmart/actions/get-supported-carrier-package-types/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Walmart `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/walmart/actions/get-supported-carrier-package-types/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "carrierShortName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/walmart/actions/get-supported-carrier-package-types/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "carrierShortName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `carrierShortName` | string | yes | Provide a `carrierShortName` or pass `ALL` to fetch all package types of supported carriers |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dimensionUnit": "string",
      "height": 1,
      "id": "string",
      "length": 1,
      "packageTypeDisplayName": "Ava Chen",
      "packageTypeShortName": "Ava Chen",
      "width": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dimensionUnit` | string |  |
| `height` | number |  |
| `id` | string |  |
| `length` | number |  |
| `packageTypeDisplayName` | string |  |
| `packageTypeShortName` | string |  |
| `width` | number |  |

## Native endpoint

Through the native Walmart API, this operation is `GET /v3/shipping/labels/carriers/:carrierShortName/package-types` (base URL `https://{{credentials.environment}}.walmartapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-supported-carrier-package-types.md) for the provider-specific parameters and requirements.

