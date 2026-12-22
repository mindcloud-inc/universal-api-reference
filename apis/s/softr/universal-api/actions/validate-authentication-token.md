# Softr: Validate Authentication Token



```
POST https://connect.mindcloud.co/v2/universal/apps/softr/actions/validate-authentication-token/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Softr `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/softr/actions/validate-authentication-token/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jwt": "eyJhbGciOi..."
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/softr/actions/validate-authentication-token/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "jwt": "eyJhbGciOi..."
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `jwt` | string | yes | JWT token for the Softr user session to validate. Example: `eyJhbGciOi...`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "isValid": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `isValid` | boolean |  |

## Native endpoint

Through the native Softr API, this operation is `POST https://priscilla41205.softr.app/v1/api/users/validate-token` (base URL `https://tables-api.softr.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-authentication-token.md) for the provider-specific parameters and requirements.

