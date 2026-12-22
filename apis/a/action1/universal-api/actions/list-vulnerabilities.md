# Action1: List Vulnerabilities

Retrieves vulnerabilities from Action1 for an organization.

```
POST https://connect.mindcloud.co/v2/universal/apps/action1/actions/list-vulnerabilities/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Action1 `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/action1/actions/list-vulnerabilities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orgId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/action1/actions/list-vulnerabilities/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orgId": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orgId` | string | yes | Provide an organization ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cisa_kev": "string",
      "cve_id": "string",
      "cvss_score": "string",
      "endpoints_count": 1,
      "organization_id": "string",
      "organization_ids": "string",
      "published_date": "string",
      "remediation_deadline": "string",
      "remediation_status": "string",
      "software": "string",
      "vector_string": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cisa_kev` | string |  |
| `cve_id` | string |  |
| `cvss_score` | string |  |
| `endpoints_count` | number |  |
| `organization_id` | string |  |
| `organization_ids` | string |  |
| `published_date` | string |  |
| `remediation_deadline` | string |  |
| `remediation_status` | string |  |
| `software` | string |  |
| `vector_string` | string |  |

## Native endpoint

Through the native Action1 API, this operation is `GET /vulnerabilities/:orgId` (base URL `https://app.action1.com/api/3.0`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-vulnerabilities.md) for the provider-specific parameters and requirements.

