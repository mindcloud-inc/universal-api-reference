# Paperform: List Form Partial Submissions

Retrieves partial submissions from a Paperform form.

```
POST https://connect.mindcloud.co/v2/universal/apps/paperform/actions/list-form-partial-submissions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Paperform `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/paperform/actions/list-form-partial-submissions/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/paperform/actions/list-form-partial-submissions/run', {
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
| `slugOrId` | list<string> | yes | Example: `contact-us or 123456`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountTimezone": "string",
      "createdAt": "string",
      "createdAtUtc": "2026-05-07T12:00:00.000Z",
      "data": {},
      "formId": "string",
      "formSlugOrId": "string",
      "id": "string",
      "lastAnswered": "string",
      "updatedAt": "string",
      "updatedAtUtc": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountTimezone` | string | Timezone configured on the Paperform account. |
| `createdAt` | string | Creation timestamp in the account timezone. |
| `createdAtUtc` | date | Creation timestamp in UTC. |
| `data` | object | Saved answer payload keyed by Paperform field keys. |
| `formId` | string | Paperform form ID for the partial submission. |
| `formSlugOrId` | string | Form slug or ID used to build provider URLs. |
| `id` | string | Paperform partial submission ID. |
| `lastAnswered` | string | Field key for the last answered question. |
| `updatedAt` | string | Last update timestamp in the account timezone. |
| `updatedAtUtc` | date | Last update timestamp in UTC. |

## Native endpoint

Through the native Paperform API, this operation is `GET /forms/:slug_or_id/partial-submissions` (base URL `https://api.paperform.co/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-form-partial-submissions.md) for the provider-specific parameters and requirements.

