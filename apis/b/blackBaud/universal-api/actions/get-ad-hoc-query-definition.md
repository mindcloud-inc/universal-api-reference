# BlackBaud: Get Ad-hoc Query Definition



```
POST https://connect.mindcloud.co/v2/universal/apps/blackBaud/actions/get-ad-hoc-query-definition/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BlackBaud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blackBaud/actions/get-ad-hoc-query-definition/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "queryId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/blackBaud/actions/get-ad-hoc-query-definition/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "queryId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `queryId` | string | yes | GUID of a saved Altru ad-hoc query. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "filter_fields": [
        {}
      ],
      "group_filter_fields": [
        {}
      ],
      "id": "string",
      "name": "Ava Chen",
      "query_view_id": "string",
      "record_type": "string",
      "select_fields": [
        {}
      ],
      "sort_fields": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `filter_fields` | array<object> |  |
| `group_filter_fields` | array<object> |  |
| `id` | string |  |
| `name` | string |  |
| `query_view_id` | string |  |
| `record_type` | string |  |
| `select_fields` | array<object> |  |
| `sort_fields` | array<object> |  |

## Native endpoint

Through the native BlackBaud API, this operation is `GET alt-anamg/adhocqueries/:queryId/definition` (base URL `https://api.sky.blackbaud.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-ad-hoc-query-definition.md) for the provider-specific parameters and requirements.

