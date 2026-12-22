# Simpro: Get Current User



```
POST https://connect.mindcloud.co/v2/universal/apps/simpro/actions/get-current-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Simpro `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/simpro/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/simpro/actions/get-current-user/run', {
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
      "accessibleCompanies": [
        {
          "id": 1,
          "name": "Ava Chen"
        }
      ],
      "id": 1,
      "name": "Ava Chen",
      "preferredLanguage": "string",
      "type": "string",
      "typeID": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accessibleCompanies[].id` | number |  |
| `accessibleCompanies[].name` | string |  |
| `id` | number |  |
| `name` | string |  |
| `preferredLanguage` | string |  |
| `type` | string |  |
| `typeID` | number |  |

## Native endpoint

Through the native Simpro API, this operation is `GET /currentUser/` (base URL `{{credentials.buildUrl}}/api/v1.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-user.md) for the provider-specific parameters and requirements.

