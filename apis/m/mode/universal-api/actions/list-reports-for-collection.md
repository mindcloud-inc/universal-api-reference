# Mode: List Reports For Collection

List reports in a specific Mode collection.

```
POST https://connect.mindcloud.co/v2/universal/apps/mode/actions/list-reports-for-collection/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mode `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mode/actions/list-reports-for-collection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "space": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mode/actions/list-reports-for-collection/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "space": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `space` | string | yes | Mode collection token. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountId": 1,
      "accountUsername": "Ava Chen",
      "archived": true,
      "chartCount": 1,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "drilldownsEnabled": true,
      "editedAt": "2026-05-07T12:00:00.000Z",
      "expectedRuntime": 1,
      "id": 1,
      "lastRunAt": "2026-05-07T12:00:00.000Z",
      "lastSuccessfullyRunAt": "2026-05-07T12:00:00.000Z",
      "Links": {},
      "manualRunDisabled": true,
      "name": "Ava Chen",
      "public": true,
      "publishedAt": "2026-05-07T12:00:00.000Z",
      "queryCount": 1,
      "runPrivately": true,
      "runsCount": 1,
      "spaceToken": "string",
      "token": "string",
      "type": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | number | Mode account ID. |
| `accountUsername` | string | Mode account username. |
| `archived` | boolean | Whether the report is archived. |
| `chartCount` | number | Number of report charts. |
| `createdAt` | date | Creation timestamp. |
| `description` | string | Report description. |
| `drilldownsEnabled` | boolean | Whether drilldowns are enabled. |
| `editedAt` | date | Last edited timestamp. |
| `expectedRuntime` | number | Expected report runtime. |
| `id` | number | Mode report ID. |
| `lastRunAt` | date | Last run timestamp. |
| `lastSuccessfullyRunAt` | date | Last successful run timestamp. |
| `Links` | object | Mode HAL links. |
| `manualRunDisabled` | boolean | Whether manual runs are disabled. |
| `name` | string | Report name. |
| `public` | boolean | Whether the report is public. |
| `publishedAt` | date | Publication timestamp. |
| `queryCount` | number | Number of report queries. |
| `runPrivately` | boolean | Whether runs execute privately. |
| `runsCount` | number | Number of report runs. |
| `spaceToken` | string | Collection token containing the report. |
| `token` | string | Mode report token. |
| `type` | string | Report type. |
| `updatedAt` | date | Last update timestamp. |

## Native endpoint

Through the native Mode API, this operation is `GET /spaces/[:space]/reports` (base URL `https://app.mode.com/api/{{credentials.workspace}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-reports-for-collection.md) for the provider-specific parameters and requirements.

