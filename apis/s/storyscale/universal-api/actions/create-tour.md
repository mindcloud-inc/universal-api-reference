# Storyscale: Create Tour



```
POST https://connect.mindcloud.co/v2/universal/apps/storyscale/actions/create-tour/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Storyscale `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/storyscale/actions/create-tour/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/storyscale/actions/create-tour/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `conversionEnabled` | boolean | no | Whether conversion tracking is enabled for the tour. |
| `description` | string | no | Description of the tour. |
| `isActive` | boolean | no | Whether the tour is active. |
| `isPublished` | boolean | no | Whether the tour is published. |
| `isTemplate` | boolean | no | Whether the tour is a template. |
| `name` | string | no | Name of the tour. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {},
      "status": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Created tour payload returned by Storyscale. |
| `status` | object | Top-level API status object. |

## Native endpoint

Through the native Storyscale API, this operation is `POST /v1/tour/create/` (base URL `https://prodapi.storyscale.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-tour.md) for the provider-specific parameters and requirements.

