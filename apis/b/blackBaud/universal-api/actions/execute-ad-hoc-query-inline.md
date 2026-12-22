# BlackBaud: Execute Ad-hoc Query Inline



```
POST https://connect.mindcloud.co/v2/universal/apps/blackBaud/actions/execute-ad-hoc-query-inline/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BlackBaud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blackBaud/actions/execute-ad-hoc-query-inline/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query_view_id": "string",
    "select_fields[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/blackBaud/actions/execute-ad-hoc-query-inline/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query_view_id": "string",
      "select_fields[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `execute_async` | boolean | no | Leave false for inline execution. |
| `filter_fields[]` | array | no | Full filter_fields array from the definition with only the target date values changed. Preserve date_filter_types: IsBetween with two dates needs two SpecificDate entries. |
| `group_filter_fields[]` | array | no | HAVING predicates from the definition, if present. |
| `limit` | number | no | Page size; pair with start in the POST body. |
| `max_records` | number | no | Optional server-side row cap; omit to avoid truncating the month. |
| `query_view_id` | string | yes | GUID of the query view from the saved definition. |
| `select_fields[]` | array | yes | Complete output-field array from the definition. |
| `sort_fields[]` | array | no | Complete sort array from the definition. |
| `start` | number | no | Zero-based offset. Use 0 for the first page, then increment by the returned page length. |
| `suppress_duplicate_rows` | boolean | no | Pass the saved definition's suppress_duplicate_rows value for faithful inline execution. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native BlackBaud API returns.

## Native endpoint

Through the native BlackBaud API, this operation is `POST alt-anamg/adhocqueries/executions` (base URL `https://api.sky.blackbaud.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/execute-ad-hoc-query-inline.md) for the provider-specific parameters and requirements.

