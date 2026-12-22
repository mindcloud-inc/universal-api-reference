# Zoho Connect: Get My Boards

Retrieves your boards from Zoho Connect.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoConnect/actions/get-my-boards/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Connect `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoConnect/actions/get-my-boards/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "scopeID": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoConnect/actions/get-my-boards/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "scopeID": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `boardsModifiedTime` | number | no | Fetch boards modified after this Unix timestamp in milliseconds. |
| `scopeID` | string | yes | ID of the network to fetch boards from. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "myBoards": {
        "boards": [
          {}
        ],
        "boardsModifiedTime": "string",
        "defaultPriority": [
          {}
        ],
        "defaultStatus": [
          {}
        ],
        "privateUserTags": [
          {}
        ]
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `myBoards.boards` | array<object> |  |
| `myBoards.boardsModifiedTime` | string |  |
| `myBoards.defaultPriority` | array<object> |  |
| `myBoards.defaultStatus` | array<object> |  |
| `myBoards.privateUserTags` | array<object> |  |

## Native endpoint

Through the native Zoho Connect API, this operation is `GET /pulse/api/myBoards` (base URL `https://connect.zoho.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-my-boards.md) for the provider-specific parameters and requirements.

