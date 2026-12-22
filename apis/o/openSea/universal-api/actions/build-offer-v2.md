# OpenSea: Build Criteria Offer

Builds a criteria offer in OpenSea.

```
POST https://connect.mindcloud.co/v2/universal/apps/openSea/actions/build-offer-v2/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OpenSea `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openSea/actions/build-offer-v2/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "offerer": "string",
    "quantity": 1,
    "criteria": {},
    "protocolAddress": "string",
    "offerProtectionEnabled": true
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openSea/actions/build-offer-v2/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "offerer": "string",
      "quantity": 1,
      "criteria": {},
      "protocolAddress": "string",
      "offerProtectionEnabled": true
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `offerer` | string | yes |  |
| `quantity` | number | yes |  |
| `criteria` | object | yes |  |
| `protocolAddress` | string | yes |  |
| `offerProtectionEnabled` | boolean | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "result": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `result` | object |  |

## Native endpoint

Through the native OpenSea API, this operation is `POST /api/v2/offers/build` (base URL `https://api.opensea.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/build-offer-v2.md) for the provider-specific parameters and requirements.

