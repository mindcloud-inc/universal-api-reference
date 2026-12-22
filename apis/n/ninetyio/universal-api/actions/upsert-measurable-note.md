# Ninety.io: Create or Update Measurable Note

Creates or updates a measurable note in Ninety.io for a period.

```
POST https://connect.mindcloud.co/v2/universal/apps/ninetyio/actions/upsert-measurable-note/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ninety.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ninetyio/actions/upsert-measurable-note/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "kpiId": "string",
    "note": "string",
    "periodStartDate": "2026-05-07T12:00:00.000Z"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ninetyio/actions/upsert-measurable-note/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "kpiId": "string",
      "note": "string",
      "periodStartDate": "2026-05-07T12:00:00.000Z"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `kpiId` | string | yes |  |
| `note` | string | yes |  |
| `periodStartDate` | date | yes |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Ninety.io API returns.

## Native endpoint

Through the native Ninety.io API, this operation is `POST /v1/scorecard/kpis/:kpiId/notes` (base URL `https://api.public.ninety.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/upsert-measurable-note.md) for the provider-specific parameters and requirements.

