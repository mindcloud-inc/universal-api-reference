# Onethread: Get User Meta Data



```
POST https://connect.mindcloud.co/v2/universal/apps/onethread/actions/get-user-meta-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Onethread `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/onethread/actions/get-user-meta-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/onethread/actions/get-user-meta-data/run', {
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
      "accounts": [
        {}
      ],
      "companies": [
        {}
      ],
      "favouriteProjectLists": [
        {}
      ],
      "labels": [
        {}
      ],
      "projects": [
        {}
      ],
      "statuses": [
        {}
      ],
      "taskAssigns": [
        {}
      ],
      "taskLabels": [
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
| `accounts` | array<object> |  |
| `companies` | array<object> |  |
| `favouriteProjectLists` | array<object> |  |
| `labels` | array<object> |  |
| `projects` | array<object> |  |
| `statuses` | array<object> |  |
| `taskAssigns` | array<object> |  |
| `taskLabels` | array<object> |  |

## Native endpoint

Through the native Onethread API, this operation is `GET /accounts/user-meta-data` (base URL `https://api.onethread.app/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-meta-data.md) for the provider-specific parameters and requirements.

