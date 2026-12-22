# Voucherify: Get Publication



```
POST https://connect.mindcloud.co/v2/universal/apps/voucherify/actions/get-publication/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Voucherify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/voucherify/actions/get-publication/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "publicationId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/voucherify/actions/get-publication/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "publicationId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `publicationId` | string | yes | Voucherify publication identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "campaignName": "Ava Chen",
      "customerId": "string",
      "id": "string",
      "object": "string",
      "result": "string",
      "voucherCode": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `campaignName` | string |  |
| `customerId` | string |  |
| `id` | string |  |
| `object` | string |  |
| `result` | string |  |
| `voucherCode` | string |  |

## Native endpoint

Through the native Voucherify API, this operation is `GET /publications/:publicationId` (base URL `https://us1.api.voucherify.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-publication.md) for the provider-specific parameters and requirements.

