# Teamhood: List Timelogs

Retrieves timelogs from Teamhood by request filters.

```
POST https://connect.mindcloud.co/v2/universal/apps/teamhood/actions/list-timelogs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Teamhood `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teamhood/actions/list-timelogs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/teamhood/actions/list-timelogs/run', {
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
| `endDate` | string | no | The inclusive timelog window end in ISO 8601 format. |
| `startDate` | string | no | The inclusive timelog window start in ISO 8601 format. |
| `workspaceId` | string | no | The workspace to query timelogs for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "timelogs": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `timelogs` | array<object> | Timelog entries returned for the requested workspace and date range. |

## Native endpoint

Through the native Teamhood API, this operation is `POST /timelogs` (base URL `https://api-mindcloud1.teamhood.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-timelogs.md) for the provider-specific parameters and requirements.

