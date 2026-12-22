# LoginRadius: Query Custom Objects

Retrieves custom object records from LoginRadius by query.

```
POST https://connect.mindcloud.co/v2/universal/apps/loginRadius/actions/query-custom-objects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LoginRadius `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loginRadius/actions/query-custom-objects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customObject": "profileNote"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/loginRadius/actions/query-custom-objects/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customObject": "profileNote"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customObject` | string | yes | Name of the custom object. Example: `profileNote`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `region` | string | no | Region filter for the results. Example: `us`. |
| `from` | date | no | Start date for the custom object query range. Example: `2026-01-01T00:00:00.000Z`. |
| `to` | date | no | End date for the custom object query range. Example: `2026-12-31T23:59:59.999Z`. |
| `size` | number | no | Maximum number of records to return. Example: `25`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native LoginRadius API returns.

## Native endpoint

Through the native LoginRadius API, this operation is `POST https://cloud-api.loginradius.com/customobject` (base URL `https://api.loginradius.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/query-custom-objects.md) for the provider-specific parameters and requirements.

