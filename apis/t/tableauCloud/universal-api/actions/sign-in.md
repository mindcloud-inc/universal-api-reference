# Tableau Cloud: Sign In

Signs in to Tableau Cloud and returns an auth token.

```
POST https://connect.mindcloud.co/v2/universal/apps/tableauCloud/actions/sign-in/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tableau Cloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tableauCloud/actions/sign-in/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tableauCloud/actions/sign-in/run', {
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
      "estimatedTimeToExpiration": "string",
      "site": {
        "contentUrl": "https://example.com",
        "id": "string"
      },
      "token": "string",
      "user": {
        "id": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `estimatedTimeToExpiration` | string | Approximate PAT time to expiration. |
| `site.contentUrl` | string | Signed-in site content URL. |
| `site.id` | string | Signed-in site ID. |
| `token` | string | Tableau authentication token. |
| `user.id` | string | Signed-in user ID. |

## Native endpoint

Through the native Tableau Cloud API, this operation is `POST /auth/signin` (base URL `https://us-east-1.online.tableau.com/api/3.28`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/sign-in.md) for the provider-specific parameters and requirements.

