# Resco Cloud: List OData Entity Sets

Retrieves OData entity sets from Resco Cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/rescoCloud/actions/list-o-data-entity-sets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Resco Cloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rescoCloud/actions/list-o-data-entity-sets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rescoCloud/actions/list-o-data-entity-sets/run', {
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

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Resco Cloud API returns.

## Native endpoint

Through the native Resco Cloud API, this operation is `GET https://{{credentials.organization}}.rescocrm.com/odata/v4/` (base URL `https://{{credentials.organization}}.app.resco.net/rest/v1/data`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-o-data-entity-sets.md) for the provider-specific parameters and requirements.

