# Kite Suite: Get all campaigns by workspace



```
POST https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/get-all-campaigns-by-workspace/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kite Suite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/get-all-campaigns-by-workspace/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/get-all-campaigns-by-workspace/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "_id": "string",
      "campaignStart": "string",
      "createdAt": "string",
      "createdBy": "string",
      "end": "string",
      "isTrashed": true,
      "leads": [
        "string"
      ],
      "name": "Ava Chen",
      "options": {},
      "schedules": [
        "string"
      ],
      "sequences": [
        "string"
      ],
      "start": "string",
      "status": "string",
      "unsubscribe": [
        "string"
      ],
      "updatedAt": "string",
      "workspace": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_id` | string | Campaign ID. |
| `campaignStart` | string | Campaign start time. |
| `createdAt` | string | Campaign creation timestamp. |
| `createdBy` | string | User ID of the campaign creator. |
| `end` | string | End date of the campaign. |
| `isTrashed` | boolean | Flag indicating if the campaign is trashed. |
| `leads` | array<string> |  |
| `name` | string | Name of the campaign. |
| `options` | object |  |
| `schedules` | array<string> |  |
| `sequences` | array<string> |  |
| `start` | string | Start date of the campaign. |
| `status` | string | Campaign status. |
| `unsubscribe` | array |  |
| `updatedAt` | string | Campaign last update timestamp. |
| `workspace` | string | Workspace ID associated with the campaign. |

## Native endpoint

Through the native Kite Suite API, this operation is `GET /api/v1/campaign` (base URL `https://api.kitesuite.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-all-campaigns-by-workspace.md) for the provider-specific parameters and requirements.

