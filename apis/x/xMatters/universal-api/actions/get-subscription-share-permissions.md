# xMatters: Get subscription share permissions

Retrieves subscription share permissions from your xMatters instance.

```
POST https://connect.mindcloud.co/v2/universal/apps/xMatters/actions/get-subscription-share-permissions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a xMatters `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xMatters/actions/get-subscription-share-permissions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xMatters/actions/get-subscription-share-permissions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `subscriptionId` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "data": [
        {
          "permissibleActions": {
            "editSubscription": true,
            "subscribe": true,
            "subscribeOthers": true,
            "viewSubscription": true
          },
          "sharedWith": {
            "firstName": "Ava",
            "id": "string",
            "lastName": "Chen",
            "links": {
              "self": "https://example.com"
            },
            "name": "Ava Chen",
            "recipientType": "string",
            "targetName": "Ava Chen"
          },
          "shareType": "string"
        }
      ],
      "links": {
        "self": "https://example.com"
      },
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `data[].permissibleActions.editSubscription` | boolean |  |
| `data[].permissibleActions.subscribe` | boolean |  |
| `data[].permissibleActions.subscribeOthers` | boolean |  |
| `data[].permissibleActions.viewSubscription` | boolean |  |
| `data[].sharedWith.firstName` | string |  |
| `data[].sharedWith.id` | string |  |
| `data[].sharedWith.lastName` | string |  |
| `data[].sharedWith.links.self` | string |  |
| `data[].sharedWith.name` | string |  |
| `data[].sharedWith.recipientType` | string |  |
| `data[].sharedWith.targetName` | string |  |
| `data[].shareType` | string |  |
| `links.self` | string |  |
| `total` | number |  |

## Native endpoint

Through the native xMatters API, this operation is `GET subscriptions/{subscriptionId}/share-permissions` (base URL `https://mindcloud.xmatters.com/api/xm/1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-subscription-share-permissions.md) for the provider-specific parameters and requirements.

