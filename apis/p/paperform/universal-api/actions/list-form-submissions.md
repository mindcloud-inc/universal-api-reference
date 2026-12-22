# Paperform: List Form Submissions

Retrieves submissions from a Paperform form.

```
POST https://connect.mindcloud.co/v2/universal/apps/paperform/actions/list-form-submissions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Paperform `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/paperform/actions/list-form-submissions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "slugOrId": "contact-us or 123456"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/paperform/actions/list-form-submissions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "slugOrId": "contact-us or 123456"
    },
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
| `slugOrId` | list<string> | yes | The Paperform form slug or numeric ID. Example: `contact-us or 123456`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountTimezone": "string",
      "charge": {},
      "createdAt": "string",
      "createdAtUtc": "2026-05-07T12:00:00.000Z",
      "data": {},
      "device": {},
      "formId": "string",
      "formSlugOrId": "string",
      "id": "string",
      "ipAddress": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountTimezone` | string | Timezone configured on the Paperform account. |
| `charge` | object | Payment summary attached to the submission. |
| `createdAt` | string | Submission creation timestamp in the account timezone. |
| `createdAtUtc` | date | Submission creation timestamp in UTC. |
| `data` | object | Submitted answer payload keyed by Paperform field keys. |
| `device` | object | Device and browser details captured by Paperform. |
| `formId` | string | Paperform form ID for the submission. |
| `formSlugOrId` | string | Form slug or ID used to build the Paperform submissions URL. |
| `id` | string | Paperform submission ID. |
| `ipAddress` | string | IP address captured for the submission. |

## Native endpoint

Through the native Paperform API, this operation is `GET /forms/:slug_or_id/submissions` (base URL `https://api.paperform.co/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-form-submissions.md) for the provider-specific parameters and requirements.

