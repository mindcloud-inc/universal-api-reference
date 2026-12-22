# SigParser: List Contacts With Relationship Metrics



```
POST https://connect.mindcloud.co/v2/universal/apps/sigParser/actions/list-contacts-with-relationship-metrics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SigParser `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sigParser/actions/list-contacts-with-relationship-metrics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sigParser/actions/list-contacts-with-relationship-metrics/run', {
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
| `expandRelationshipMetricsType` | string | no | Which contacts to include in relationship_metrics: INTERNAL, EXTERNAL, or ALL. |
| `page` | number | no | Page 1 is the first page of results. |
| `take` | number | no | How many contacts per page. Max 200. |
| `expandRelationshipMetricsHistory` | boolean | no | Expand the history within the relationship metrics. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native SigParser API returns.

## Native endpoint

Through the native SigParser API, this operation is `POST /api/Contacts/List` (base URL `https://ipaas.sigparser.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-contacts-with-relationship-metrics.md) for the provider-specific parameters and requirements.

