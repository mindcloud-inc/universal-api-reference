# Wrangle: Get Inboxes



```
POST https://connect.mindcloud.co/v2/universal/apps/wrangle/actions/get-inboxes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wrangle `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wrangle/actions/get-inboxes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wrangle/actions/get-inboxes/run', {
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
      "inboxes": [
        {
          "createdAt": "string",
          "creatorId": "string",
          "defaultUserRole": "string",
          "description": {},
          "id": "string",
          "name": "Ava Chen",
          "status": "string",
          "updatedAt": "string",
          "userRoles": [
            {
              "role": "string",
              "userId": "string"
            }
          ]
        }
      ],
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `inboxes[].createdAt` | string |  |
| `inboxes[].creatorId` | string |  |
| `inboxes[].defaultUserRole` | string |  |
| `inboxes[].description` | object |  |
| `inboxes[].id` | string |  |
| `inboxes[].name` | string |  |
| `inboxes[].status` | string |  |
| `inboxes[].updatedAt` | string |  |
| `inboxes[].userRoles[].role` | string |  |
| `inboxes[].userRoles[].userId` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native Wrangle API, this operation is `GET /inboxes` (base URL `https://slack.wrangle.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-inboxes.md) for the provider-specific parameters and requirements.

