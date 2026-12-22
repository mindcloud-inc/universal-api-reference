# Asana: Get time periods

Retrieves time periods from Asana.

```
POST https://connect.mindcloud.co/v2/universal/apps/asanaNew/actions/get-time-periods/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Asana `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/asanaNew/actions/get-time-periods/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspace": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/asanaNew/actions/get-time-periods/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspace": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `endOn` | date | no |  |
| `startOn` | date | no |  |
| `workspace` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "displayName": "Ava Chen",
      "endOn": "2026-05-07T12:00:00.000Z",
      "gid": "string",
      "period": "string",
      "resourceType": "string",
      "startOn": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `displayName` | string |  |
| `endOn` | date |  |
| `gid` | string |  |
| `period` | string |  |
| `resourceType` | string |  |
| `startOn` | date |  |

## Native endpoint

Through the native Asana API, this operation is `GET time_periods` (base URL `https://app.asana.com/api/1.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-time-periods.md) for the provider-specific parameters and requirements.

