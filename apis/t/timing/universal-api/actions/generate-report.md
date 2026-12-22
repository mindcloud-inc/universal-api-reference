# Timing: Generate Report

Retrieves a time and app usage report from Timing.

```
POST https://connect.mindcloud.co/v2/universal/apps/timing/actions/generate-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Timing `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timing/actions/generate-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timing/actions/generate-report/run', {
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
| `startDateMin` | string | no |  |
| `startDateMax` | string | no |  |
| `projects[]` | array<string> | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "billingStatus": "string",
      "duration": 1,
      "endDate": "2026-05-07T12:00:00.000Z",
      "notes": "string",
      "project": {
        "color": "string",
        "customFields": {},
        "defaultBillingStatus": "string",
        "isArchived": true,
        "notes": "string",
        "parent": "string",
        "productivityScore": 1,
        "self": "string",
        "teamId": "string",
        "title": "string",
        "titleChain": [
          "string"
        ]
      },
      "startDate": "2026-05-07T12:00:00.000Z",
      "title": "string",
      "user": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `billingStatus` | string |  |
| `duration` | number |  |
| `endDate` | date |  |
| `notes` | string |  |
| `project` | object |  |
| `project.color` | string |  |
| `project.customFields` | object |  |
| `project.defaultBillingStatus` | string |  |
| `project.isArchived` | boolean |  |
| `project.notes` | string |  |
| `project.parent` | string |  |
| `project.productivityScore` | number |  |
| `project.self` | string |  |
| `project.teamId` | string |  |
| `project.title` | string |  |
| `project.titleChain` | array<string> |  |
| `startDate` | date |  |
| `title` | string |  |
| `user` | string |  |

## Native endpoint

Through the native Timing API, this operation is `GET /report` (base URL `https://web.timingapp.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-report.md) for the provider-specific parameters and requirements.

