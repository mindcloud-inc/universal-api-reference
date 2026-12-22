# LoginRadius: Retrieve Roles by UID

Retrieves assigned roles from LoginRadius by UID.

```
POST https://connect.mindcloud.co/v2/universal/apps/loginRadius/actions/retrieve-roles-by-uid/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LoginRadius `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loginRadius/actions/retrieve-roles-by-uid/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uid": "743a88db13d1411b9a0c68d7218f1703"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/loginRadius/actions/retrieve-roles-by-uid/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "uid": "743a88db13d1411b9a0c68d7218f1703"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `uid` | string | yes | UID of the user. Example: `743a88db13d1411b9a0c68d7218f1703`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "roles": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `roles[]` | string |  |

## Native endpoint

Through the native LoginRadius API, this operation is `GET /identity/v2/manage/account/:uid/role` (base URL `https://api.loginradius.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-roles-by-uid.md) for the provider-specific parameters and requirements.

