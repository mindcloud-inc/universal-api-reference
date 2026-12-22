# Jaicob: List Applications



```
POST https://connect.mindcloud.co/v2/universal/apps/jaicob/actions/list-applications/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Jaicob `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jaicob/actions/list-applications/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jaicob/actions/list-applications/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `clientId` | string | no | Optional client filter. |
| `locationId` | string | no | Optional location filter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "actionRequired": true,
      "applicant": {},
      "appliedWith": "string",
      "client": {},
      "coverLetter": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "rejectedExplanation": "string",
      "rejectedOn": "2026-05-07T12:00:00.000Z",
      "rejectedReason": "string",
      "remarks": "string",
      "stage": "string",
      "status": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "vacancy": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `actionRequired` | boolean |  |
| `applicant` | object |  |
| `appliedWith` | string |  |
| `client` | object |  |
| `coverLetter` | string |  |
| `createdAt` | date |  |
| `id` | string |  |
| `rejectedExplanation` | string |  |
| `rejectedOn` | date |  |
| `rejectedReason` | string |  |
| `remarks` | string |  |
| `stage` | string |  |
| `status` | string |  |
| `updatedAt` | date |  |
| `vacancy` | object |  |

## Native endpoint

Through the native Jaicob API, this operation is `GET /applications/public` (base URL `https://api.jaicob.ai`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-applications.md) for the provider-specific parameters and requirements.

