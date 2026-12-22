# Rownd Data Privacy: Delete OIDC Client



```
POST https://connect.mindcloud.co/v2/universal/apps/rowndDataPrivacy/actions/delete-oidc-client/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rownd Data Privacy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rowndDataPrivacy/actions/delete-oidc-client/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "client": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rowndDataPrivacy/actions/delete-oidc-client/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "client": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `client` | string | yes | Rownd OIDC client identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "deleted": true,
      "id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `deleted` | boolean | Whether the client was deleted. |
| `id` | string | Deleted OIDC client identifier. |

## Native endpoint

Through the native Rownd Data Privacy API, this operation is `DELETE /oidc-clients/:client` (base URL `https://api.rownd.io/applications/{{credentials.appId}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-oidc-client.md) for the provider-specific parameters and requirements.

