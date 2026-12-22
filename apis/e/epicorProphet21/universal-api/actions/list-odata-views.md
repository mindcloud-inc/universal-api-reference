# Epicor Prophet 21: List OData Views



```
POST https://connect.mindcloud.co/v2/universal/apps/epicorProphet21/actions/list-odata-views/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Epicor Prophet 21 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/epicorProphet21/actions/list-odata-views/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/epicorProphet21/actions/list-odata-views/run', {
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
      "kind": "string",
      "name": "Ava Chen",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `kind` | string |  |
| `name` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Epicor Prophet 21 API, this operation is `GET /odataservice/odata/view/` (base URL `{{credentials.apiUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-odata-views.md) for the provider-specific parameters and requirements.

