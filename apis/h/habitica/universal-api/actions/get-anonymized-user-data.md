# Habitica: Get Anonymized User Data

Retrieves anonymized user data from Habitica.

```
POST https://connect.mindcloud.co/v2/universal/apps/habitica/actions/get-anonymized-user-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Habitica `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/habitica/actions/get-anonymized-user-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/habitica/actions/get-anonymized-user-data/run', {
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
      "tasks": [
        {}
      ],
      "user": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `tasks` | array<object> |  |
| `user` | object |  |

## Native endpoint

Through the native Habitica API, this operation is `GET /user/anonymized` (base URL `https://habitica.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-anonymized-user-data.md) for the provider-specific parameters and requirements.

