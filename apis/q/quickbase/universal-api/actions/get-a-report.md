# Quickbase: Get a Report

Retrieves a Quickbase report by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/quickbase/actions/get-a-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Quickbase `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quickbase/actions/get-a-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "tableId": "string",
    "reportId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quickbase/actions/get-a-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "tableId": "string",
      "reportId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `tableId` | string | yes | The Quickbase table identifier. |
| `reportId` | string | yes | The Quickbase report identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "id": "string",
      "name": "Ava Chen",
      "ownerId": 1,
      "properties": {},
      "query": {},
      "type": "string",
      "usedCount": 1,
      "usedLast": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string | The report description. |
| `id` | string | The report identifier. |
| `name` | string | The report name. |
| `ownerId` | number | The owner user ID when present. |
| `properties` | object | The report properties. |
| `query` | object | The configured report query. |
| `type` | string | The report type. |
| `usedCount` | number | How many times the report was used. |
| `usedLast` | date | When the report was last used. |

## Native endpoint

Through the native Quickbase API, this operation is `GET v1/reports/:reportId` (base URL `https://api.quickbase.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-a-report.md) for the provider-specific parameters and requirements.

