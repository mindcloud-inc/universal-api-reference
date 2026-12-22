# Leiga: List Project Sprints

Retrieves sprints for a project in Leiga.

```
POST https://connect.mindcloud.co/v2/universal/apps/leiga/actions/list-project-sprints/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Leiga `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leiga/actions/list-project-sprints/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leiga/actions/list-project-sprints/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | number | yes | Project ID |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assignee": 1,
      "assigneeName": "Ava Chen",
      "completeDate": 1,
      "endDate": 1,
      "estimatePointTotal": 1,
      "goal": "string",
      "id": 1,
      "issueTypeCountMap": {},
      "name": "Ava Chen",
      "startDate": 1,
      "status": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assignee` | number | Sprint owner ID. |
| `assigneeName` | string | Sprint owner name. |
| `completeDate` | number | Completion timestamp. |
| `endDate` | number | End timestamp. |
| `estimatePointTotal` | number | Total estimate points. |
| `goal` | string | Sprint goal. |
| `id` | number | Sprint ID. |
| `issueTypeCountMap` | object | Issue counts by type. |
| `name` | string | Sprint name. |
| `startDate` | number | Start timestamp. |
| `status` | number | Sprint status. |

## Native endpoint

Through the native Leiga API, this operation is `POST /sprint/list-with-count` (base URL `https://app.leiga.com/openapi/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-project-sprints.md) for the provider-specific parameters and requirements.

