# Float: Get Projects Report

Retrieves a projects report from Float.

```
POST https://connect.mindcloud.co/v2/universal/apps/float/actions/get-projects-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Float `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/float/actions/get-projects-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "startDate": "string",
    "endDate": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/float/actions/get-projects-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "startDate": "string",
      "endDate": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `startDate` | string | yes | Start date of the report duration in the format YYYY-MM-DD |
| `endDate` | string | yes | End date of the report duration in the format YYYY-MM-DD |
| `projectId` | number | no | A project ID to filter the response on |

## Response

```json
{
  "success": true,
  "data": [
    {
      "projects": [
        {
          "billable": 1,
          "clientId": {},
          "name": "Ava Chen",
          "nonBillable": 1,
          "projectId": 1,
          "scheduled": 1
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `projects[].billable` | number |  |
| `projects[].clientId` | object |  |
| `projects[].name` | string |  |
| `projects[].nonBillable` | number |  |
| `projects[].projectId` | number |  |
| `projects[].scheduled` | number |  |

## Native endpoint

Through the native Float API, this operation is `GET /reports/projects` (base URL `https://api.float.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-projects-report.md) for the provider-specific parameters and requirements.

