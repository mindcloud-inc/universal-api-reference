# Bookvault: List Address Groups

Retrieves address groups from your Bookvault account.

```
POST https://connect.mindcloud.co/v2/universal/apps/bookvault/actions/list-address-groups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bookvault `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bookvault/actions/list-address-groups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bookvault/actions/list-address-groups/run', {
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
      "ContactListID": 1,
      "ContactListName": "Ava Chen",
      "DateAdded": "string",
      "DateCreated": "string",
      "Members": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ContactListID` | number |  |
| `ContactListName` | string |  |
| `DateAdded` | string |  |
| `DateCreated` | string |  |
| `Members` | array<object> |  |

## Native endpoint

Through the native Bookvault API, this operation is `GET /AddressLists` (base URL `https://api.bookvault.app/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-address-groups.md) for the provider-specific parameters and requirements.

