# Vtiger CRM: Query Records

Finds records in Vtiger CRM by query string.

```
POST https://connect.mindcloud.co/v2/universal/apps/vtigerCRM/actions/query-records/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vtiger CRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vtigerCRM/actions/query-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vtigerCRM/actions/query-records/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Vtiger query string, for example select id, firstname, lastname from Contacts limit 0, 2; |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "label": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | Vtiger record id when selected by the query. |
| `label` | string | Vtiger record label when returned by the query. |
| `url` | string | Vtiger record URL when returned by the query. |

## Native endpoint

Through the native Vtiger CRM API, this operation is `GET /query` (base URL `{{credentials.apiBaseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/query-records.md) for the provider-specific parameters and requirements.

