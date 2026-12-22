# Beds24: List Airbnb Listings

Retrieves Airbnb listings from Beds24 by Airbnb user ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/beds24/actions/list-airbnb-listings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Beds24 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/beds24/actions/list-airbnb-listings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "airbnbUserId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/beds24/actions/list-airbnb-listings/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "airbnbUserId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `airbnbUserId` | string | yes | Connected Airbnb user ID to list listings for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "airbnbListing": {},
      "enabled": true,
      "name": "Ava Chen",
      "roomId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `airbnbListing` | object |  |
| `enabled` | boolean |  |
| `name` | string |  |
| `roomId` | number |  |

## Native endpoint

Through the native Beds24 API, this operation is `GET /channels/airbnb/listings` (base URL `https://beds24.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-airbnb-listings.md) for the provider-specific parameters and requirements.

