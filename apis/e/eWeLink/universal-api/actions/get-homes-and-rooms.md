# eWeLink: Get Homes And Rooms

Retrieves homes and rooms from eWeLink.

```
POST https://connect.mindcloud.co/v2/universal/apps/eWeLink/actions/get-homes-and-rooms/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a eWeLink `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eWeLink/actions/get-homes-and-rooms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eWeLink/actions/get-homes-and-rooms/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "currentFamilyId": "string",
      "familyList": [
        {
          "apikey": "string",
          "id": "string",
          "index": 1,
          "name": "Ava Chen",
          "roomList": [
            {
              "id": "string",
              "index": 1,
              "name": "Ava Chen"
            }
          ]
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currentFamilyId` | string |  |
| `familyList[].apikey` | string |  |
| `familyList[].id` | string |  |
| `familyList[].index` | number |  |
| `familyList[].name` | string |  |
| `familyList[].roomList[].id` | string |  |
| `familyList[].roomList[].index` | number |  |
| `familyList[].roomList[].name` | string |  |

## Native endpoint

Through the native eWeLink API, this operation is `GET /v2/family` (base URL `https://{{credentials.authorizeRequest.region}}-apia.coolkit.cc`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-homes-and-rooms.md) for the provider-specific parameters and requirements.

