# HR Partner: Get Job Listing



```
POST https://connect.mindcloud.co/v2/universal/apps/hRPartner/actions/get-job-listing/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HR Partner `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hRPartner/actions/get-job-listing/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jobID": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hRPartner/actions/get-job-listing/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "jobID": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `jobID` | string | yes | Job listing ID from HR Partner. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "customForm": {},
      "department": "string",
      "employmentStatus": "string",
      "id": "string",
      "isActive": true,
      "location": "string",
      "position": "string",
      "publishAt": "2026-05-07T12:00:00.000Z",
      "responseEmail": "ava@example.com",
      "scorecard": {},
      "selectionPanel": [
        {}
      ],
      "stages": {},
      "summary": "string",
      "title": "string",
      "unpublishAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `customForm` | object |  |
| `department` | string |  |
| `employmentStatus` | string |  |
| `id` | string |  |
| `isActive` | boolean |  |
| `location` | string |  |
| `position` | string |  |
| `publishAt` | date |  |
| `responseEmail` | string |  |
| `scorecard` | object |  |
| `selectionPanel` | array<object> |  |
| `stages` | object |  |
| `summary` | string |  |
| `title` | string |  |
| `unpublishAt` | date |  |

## Native endpoint

Through the native HR Partner API, this operation is `GET /job/:jobID` (base URL `https://api.hrpartner.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-job-listing.md) for the provider-specific parameters and requirements.

