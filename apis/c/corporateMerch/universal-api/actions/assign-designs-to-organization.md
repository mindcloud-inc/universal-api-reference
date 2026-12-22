# Corporate Merch: Assign Designs To Organization

Assigns designs to an organization in Corporate Merch.

```
POST https://connect.mindcloud.co/v2/universal/apps/corporateMerch/actions/assign-designs-to-organization/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Corporate Merch `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/corporateMerch/actions/assign-designs-to-organization/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/corporateMerch/actions/assign-designs-to-organization/run', {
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
      "id": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `name` | string |  |

## Native endpoint

Through the native Corporate Merch API, this operation is `POST /v2/organizations/{organization}/designs` (base URL `https://api.corporatemerch.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/assign-designs-to-organization.md) for the provider-specific parameters and requirements.

