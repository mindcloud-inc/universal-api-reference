# Zahara: Create Project

Creates a new project in Zahara.

```
POST https://connect.mindcloud.co/v2/universal/apps/zahara/actions/create-project/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zahara `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zahara/actions/create-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectName": "Ava Chen",
    "projectCode": "string",
    "description": "string",
    "budgetedAmount": 1,
    "start": "2026-05-07T12:00:00.000Z",
    "end": "2026-05-07T12:00:00.000Z"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zahara/actions/create-project/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectName": "Ava Chen",
      "projectCode": "string",
      "description": "string",
      "budgetedAmount": 1,
      "start": "2026-05-07T12:00:00.000Z",
      "end": "2026-05-07T12:00:00.000Z"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectName` | string | yes | Project name. |
| `projectCode` | string | yes | Project code. |
| `description` | string | yes | Project description. |
| `budgetedAmount` | number | yes | Budgeted amount. |
| `start` | date | yes | Project start date. |
| `end` | date | yes | Project end date. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ProjectId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ProjectId` | number | Created project ID returned by Zahara. |

## Native endpoint

Through the native Zahara API, this operation is `POST /api/{{credentials.businessUnitApiKey}}/Project/Add` (base URL `https://api.myzahara.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-project.md) for the provider-specific parameters and requirements.

