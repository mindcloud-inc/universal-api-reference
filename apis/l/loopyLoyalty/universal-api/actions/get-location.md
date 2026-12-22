# Loopy Loyalty: Get Location



```
POST https://connect.mindcloud.co/v2/universal/apps/loopyLoyalty/actions/get-location/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Loopy Loyalty `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loopyLoyalty/actions/get-location/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/loopyLoyalty/actions/get-location/run', {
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
| `id` | string | yes | Location ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": "string",
      "id": "string",
      "lat": 1,
      "lon": 1,
      "name": "Ava Chen",
      "object": "string",
      "showAddressOnCard": true,
      "uid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | string | Human readable address. |
| `id` | string | Location ID. |
| `lat` | number | Latitude. |
| `lon` | number | Longitude. |
| `name` | string | Location name. |
| `object` | string | Resource type marker. |
| `showAddressOnCard` | boolean | Whether the address is shown on the card. |
| `uid` | string | Owner user ID. |

## Native endpoint

Through the native Loopy Loyalty API, this operation is `GET /location/:id` (base URL `https://api.loopyloyalty.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-location.md) for the provider-specific parameters and requirements.

