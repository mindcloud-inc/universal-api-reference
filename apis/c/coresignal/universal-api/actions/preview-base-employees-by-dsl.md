# Coresignal: Preview Base Employees By DSL

Previews base employees in Coresignal from an Elasticsearch DSL query.

```
POST https://connect.mindcloud.co/v2/universal/apps/coresignal/actions/preview-base-employees-by-dsl/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Coresignal `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coresignal/actions/preview-base-employees-by-dsl/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coresignal/actions/preview-base-employees-by-dsl/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | object | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_score": 1,
      "company_name": "Ava Chen",
      "country": "string",
      "full_name": "Ava Chen",
      "headline": "string",
      "id": 1,
      "location": "string",
      "profile_url": "https://example.com",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_score` | number |  |
| `company_name` | string |  |
| `country` | string |  |
| `full_name` | string |  |
| `headline` | string |  |
| `id` | number |  |
| `location` | string |  |
| `profile_url` | string |  |
| `title` | string |  |

## Native endpoint

Through the native Coresignal API, this operation is `POST /employee_base/search/es_dsl/preview` (base URL `https://api.coresignal.com/cdapi/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/preview-base-employees-by-dsl.md) for the provider-specific parameters and requirements.

