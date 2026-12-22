# Viewpoint Vista: Search SM Objects

Search data found in Viewpoint® Vista™ Service Management ( SM ) programs.

```
POST https://connect.mindcloud.co/v2/universal/apps/viewpointVista/actions/search-sm-objects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Viewpoint Vista `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/viewpointVista/actions/search-sm-objects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "object": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/viewpointVista/actions/search-sm-objects/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "object": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `modifiedUtcAfter` | date | no | Returns objects that were modified after the specified date (ISO 8601 format). Format: `yyyy-MM-ddThh:mm:ss.fffffffZ`. Example `2019-12-11T20:16:58.3419275Z`. |
| `object` | list<string> | yes | Specify the type of Object from the Service Management V2 Direct API that you'd like to retrieve. |
| `modifiedUtcBefore` | date | no | Returns objects that were modified before the specified date (ISO 8601 format). Format: `yyyy-MM-ddThh:mm:ss.fffffffZ`. Example `2019-12-11T20:16:58.3419275Z`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Viewpoint Vista API returns.

## Native endpoint

Through the native Viewpoint Vista API, this operation is `POST v1/direct/subscribers/:subscriber_code/vista/:api/2/data/:object/cache/search` (base URL `https://api.xchange.trimble.com/connect/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-sm-objects.md) for the provider-specific parameters and requirements.

