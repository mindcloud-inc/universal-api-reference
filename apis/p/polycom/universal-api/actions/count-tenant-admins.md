# Polycom: Count Tenant Admins

Counts admin users in a selected Poly Lens tenant.

```
POST https://connect.mindcloud.co/v2/universal/apps/polycom/actions/count-tenant-admins/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Polycom `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/polycom/actions/count-tenant-admins/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "variables.params.grants[0].resourceId": "500c2d28-df9c-491a-84d7-a02ff4b2036d"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/polycom/actions/count-tenant-admins/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "variables.params.grants[0].resourceId": "500c2d28-df9c-491a-84d7-a02ff4b2036d"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `variables.params.grants[0].resourceId` | string | yes | The Poly Lens tenant ID to scope the admin user count. Example: `500c2d28-df9c-491a-84d7-a02ff4b2036d`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |

## Native endpoint

Through the native Polycom API, this operation is `POST /graphql` (base URL `https://api.silica-prod01.io.lens.poly.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/count-tenant-admins.md) for the provider-specific parameters and requirements.

