# Jobsoid: List jobs

Retrieves published jobs from Jobsoid.

```
POST https://connect.mindcloud.co/v2/universal/apps/jobsoid/actions/list-jobs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Jobsoid `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jobsoid/actions/list-jobs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jobsoid/actions/list-jobs/run', {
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
| `query` | string | no | Search published jobs by job title. Example: `software developer`. |
| `locationId` | list | no | Filter jobs by location ID. |
| `departmentId` | list | no | Filter jobs by department ID. |
| `divisionId` | list | no | Filter jobs by division ID. |
| `functionId` | list | no | Filter jobs by job function ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "applyUrl": "https://example.com",
      "attributes": [
        {}
      ],
      "closingDate": "2026-05-07T12:00:00.000Z",
      "code": "string",
      "company": "string",
      "department": {},
      "description": "string",
      "division": [
        {}
      ],
      "experience": "string",
      "function": {},
      "hostedUrl": "https://example.com",
      "id": 1,
      "industry": "string",
      "location": {},
      "positions": 1,
      "postedDate": "2026-05-07T12:00:00.000Z",
      "salary": "string",
      "slug": "string",
      "title": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `applyUrl` | string |  |
| `attributes` | array<object> |  |
| `closingDate` | date |  |
| `code` | string |  |
| `company` | string |  |
| `department` | object |  |
| `description` | string |  |
| `division` | array<object> |  |
| `experience` | string |  |
| `function` | object |  |
| `hostedUrl` | string |  |
| `id` | number |  |
| `industry` | string |  |
| `location` | object |  |
| `positions` | number |  |
| `postedDate` | date |  |
| `salary` | string |  |
| `slug` | string |  |
| `title` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Jobsoid API, this operation is `GET /api/v1/jobs` (base URL `https://demo.jobsoid.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-jobs.md) for the provider-specific parameters and requirements.

