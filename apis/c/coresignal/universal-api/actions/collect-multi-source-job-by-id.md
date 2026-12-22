# Coresignal: Collect Multi-source Job By ID

Collects a multi-source job from Coresignal by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/coresignal/actions/collect-multi-source-job-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Coresignal `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coresignal/actions/collect-multi-source-job-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jobId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coresignal/actions/collect-multi-source-job-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "jobId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `jobId` | number | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "company_domain": "string",
      "company_name": "Ava Chen",
      "country": "string",
      "employment_type": "string",
      "id": 1,
      "location": "string",
      "seniority": "string",
      "title": "string",
      "updated_at": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `company_domain` | string |  |
| `company_name` | string |  |
| `country` | string |  |
| `employment_type` | string |  |
| `id` | number |  |
| `location` | string |  |
| `seniority` | string |  |
| `title` | string |  |
| `updated_at` | string |  |

## Native endpoint

Through the native Coresignal API, this operation is `GET /job_multi_source/collect/:jobId` (base URL `https://api.coresignal.com/cdapi/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/collect-multi-source-job-by-id.md) for the provider-specific parameters and requirements.

