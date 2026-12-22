# ShareFile: Get Session



```
POST https://connect.mindcloud.co/v2/universal/apps/shareFile/actions/get-session/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ShareFile `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shareFile/actions/get-session/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shareFile/actions/get-session/run', {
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
      "AuthenticationType": "string",
      "Id": "string",
      "IsAuthenticated": true,
      "OAuth2ClientName": "Ava Chen",
      "odata": {
        "metadata": "string",
        "type": "string"
      },
      "Principal": {},
      "Tool": "string",
      "url": "https://example.com",
      "Version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `AuthenticationType` | string | The authentication type used for the session. |
| `Id` | string | The ShareFile session identifier. |
| `IsAuthenticated` | boolean | Whether the current session is authenticated. |
| `OAuth2ClientName` | string | The connected OAuth client name. |
| `odata.metadata` | string | The OData metadata URL for the session resource. |
| `odata.type` | string | The OData type name for the session resource. |
| `Principal` | object | The authenticated ShareFile principal details for the current session. |
| `Tool` | string | The ShareFile tool identifier for the session. |
| `url` | string | The API URL for the current session resource. |
| `Version` | string | The ShareFile session version field. |

## Native endpoint

Through the native ShareFile API, this operation is `GET /Sessions` (base URL `https://{{credentials.accessTokenRequest.subdomain}}.{{credentials.accessTokenRequest.apicp}}/sf/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-session.md) for the provider-specific parameters and requirements.

