# Coresignal: Collect Multi-source Employee By ID

Collects a multi-source employee from Coresignal by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/coresignal/actions/collect-multi-source-employee-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Coresignal `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coresignal/actions/collect-multi-source-employee-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "employeeId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coresignal/actions/collect-multi-source-employee-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "employeeId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `employeeId` | number | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active_experience_title": "string",
      "connections_count": 1,
      "followers_count": 1,
      "full_name": "Ava Chen",
      "headline": "string",
      "id": 1,
      "linkedin_url": "https://example.com",
      "location_city": "string",
      "location_country": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active_experience_title` | string |  |
| `connections_count` | number |  |
| `followers_count` | number |  |
| `full_name` | string |  |
| `headline` | string |  |
| `id` | number |  |
| `linkedin_url` | string |  |
| `location_city` | string |  |
| `location_country` | string |  |

## Native endpoint

Through the native Coresignal API, this operation is `GET /employee_multi_source/collect/:employeeId` (base URL `https://api.coresignal.com/cdapi/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/collect-multi-source-employee-by-id.md) for the provider-specific parameters and requirements.

