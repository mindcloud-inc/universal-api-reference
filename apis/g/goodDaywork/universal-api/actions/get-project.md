# GoodDay.work: Get Project

Retrieves a single project from GoodDay.work.

```
POST https://connect.mindcloud.co/v2/universal/apps/goodDaywork/actions/get-project/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GoodDay.work `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goodDaywork/actions/get-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "4uTCIw"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goodDaywork/actions/get-project/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "4uTCIw"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes | GoodDay project ID. Default: `4uTCIw`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "endDate": "string",
      "estimate": 1,
      "health": 1,
      "id": "string",
      "momentCreated": "string",
      "name": "Ava Chen",
      "ownerUserId": "string",
      "parentProjectId": "string",
      "priority": 1,
      "progress": 1,
      "startDate": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string | Project description. |
| `endDate` | string | Project end date. |
| `estimate` | number | Project estimate in minutes. |
| `health` | number | Project health indicator. |
| `id` | string | Project ID. |
| `momentCreated` | string | Creation timestamp. |
| `name` | string | Project name. |
| `ownerUserId` | string | Project owner user ID. |
| `parentProjectId` | string | Parent project or folder ID. |
| `priority` | number | Project priority. |
| `progress` | number | Project progress percentage. |
| `startDate` | string | Project start date. |
| `status` | string | Project status label. |

## Native endpoint

Through the native GoodDay.work API, this operation is `GET /project/:projectId` (base URL `https://api.goodday.work/2.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-project.md) for the provider-specific parameters and requirements.

