# eWeLink: HomePage

Retrieves homepage device data from eWeLink.

```
POST https://connect.mindcloud.co/v2/universal/apps/eWeLink/actions/homepage/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a eWeLink `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eWeLink/actions/homepage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eWeLink/actions/homepage/run', {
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
      "familyInfo": {
        "currentFamilyId": "string",
        "familyList": [
          {
            "id": "string",
            "name": "Ava Chen"
          }
        ]
      },
      "messageInfo": {
        "messageList": [
          {
            "msgid": "string"
          }
        ]
      },
      "thingInfo": {
        "thingList": [
          {
            "itemData": {
              "deviceid": "string"
            },
            "itemType": 1
          }
        ],
        "total": 1
      },
      "userInfo": {
        "user": {
          "apikey": "string",
          "email": "ava@example.com"
        }
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `familyInfo.currentFamilyId` | string |  |
| `familyInfo.familyList[].id` | string |  |
| `familyInfo.familyList[].name` | string |  |
| `messageInfo.messageList[].msgid` | string |  |
| `thingInfo.thingList[].itemData.deviceid` | string |  |
| `thingInfo.thingList[].itemType` | number |  |
| `thingInfo.total` | number |  |
| `userInfo.user.apikey` | string |  |
| `userInfo.user.email` | string |  |

## Native endpoint

Through the native eWeLink API, this operation is `POST /v2/homepage` (base URL `https://{{credentials.authorizeRequest.region}}-apia.coolkit.cc`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/homepage.md) for the provider-specific parameters and requirements.

