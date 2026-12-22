# Coresignal: Preview Base Jobs By DSL

Previews base jobs in Coresignal from an Elasticsearch DSL query.

```
POST https://connect.mindcloud.co/v2/universal/apps/coresignal/actions/preview-base-jobs-by-dsl/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Coresignal `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coresignal/actions/preview-base-jobs-by-dsl/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coresignal/actions/preview-base-jobs-by-dsl/run', {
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
      "company_name": "Ava Chen",
      "country": "string",
      "created": "string",
      "employment_type": "string",
      "id": 1,
      "location": "string",
      "seniority": "string",
      "title": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `company_name` | string |  |
| `country` | string |  |
| `created` | string |  |
| `employment_type` | string |  |
| `id` | number |  |
| `location` | string |  |
| `seniority` | string |  |
| `title` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Coresignal API, this operation is `POST /job_base/search/es_dsl/preview` (base URL `https://api.coresignal.com/cdapi/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/preview-base-jobs-by-dsl.md) for the provider-specific parameters and requirements.

