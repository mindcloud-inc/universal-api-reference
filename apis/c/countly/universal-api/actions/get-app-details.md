# Countly: Get App Details

Retrieves application details from Countly.

```
POST https://connect.mindcloud.co/v2/universal/apps/countly/actions/get-app-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Countly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/countly/actions/get-app-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "appId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/countly/actions/get-app-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "appId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `appId` | string | yes | Countly app ID to fetch details for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "admin": [
        [
          {}
        ]
      ],
      "app": {
        "created_at": 1,
        "edited_at": 1,
        "last_data_users": 1,
        "owner": "string",
        "owner_id": "string"
      },
      "global_admin": [
        [
          {}
        ]
      ],
      "user": [
        [
          {}
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `admin[]` | array<object> |  |
| `app.created_at` | number |  |
| `app.edited_at` | number |  |
| `app.last_data_users` | number |  |
| `app.owner` | string |  |
| `app.owner_id` | string |  |
| `global_admin[]` | array<object> |  |
| `user[]` | array<object> |  |

## Native endpoint

Through the native Countly API, this operation is `GET /o/apps/details` (base URL `https://mindcloud-fe49f15890040.flex.countly.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-app-details.md) for the provider-specific parameters and requirements.

