# EasyPost: Get Customs Info

Retrieves details for customs info from EasyPost.

```
POST https://connect.mindcloud.co/v2/universal/apps/easyPost/actions/get-customs-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EasyPost `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/easyPost/actions/get-customs-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/easyPost/actions/get-customs-info/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | EasyPost CustomsInfo ID, beginning with cstinfo_. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contentsType": "string",
      "customsCertify": true,
      "customsItems": [
        {}
      ],
      "customsSigner": "string",
      "eelPfc": "string",
      "id": "string",
      "mode": "string",
      "nonDeliveryOption": "string",
      "object": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contentsType` | string |  |
| `customsCertify` | boolean |  |
| `customsItems` | array<object> |  |
| `customsSigner` | string |  |
| `eelPfc` | string |  |
| `id` | string |  |
| `mode` | string |  |
| `nonDeliveryOption` | string |  |
| `object` | string |  |

## Native endpoint

Through the native EasyPost API, this operation is `GET /customs_infos/:id` (base URL `https://api.easypost.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-customs-info.md) for the provider-specific parameters and requirements.

