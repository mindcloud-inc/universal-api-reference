# Formester: List Submissions

Retrieves submissions from Formester.

```
POST https://connect.mindcloud.co/v2/universal/apps/formester/actions/list-submissions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Formester `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/formester/actions/list-submissions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/formester/actions/list-submissions/run', {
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
| `formUuid` | string | no | Recommended form identifier. |
| `formId` | number | no | Numeric form identifier. |
| `sort` | string | no |  |
| `order` | list<string> | no | One of: `asc`, `desc`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "data": {},
      "formId": "string",
      "id": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date | Creation timestamp |
| `data` | object | Submitted form data |
| `formId` | string | UUID of the form this submission belongs to |
| `id` | string | Submission UUID |
| `updatedAt` | date | Last update timestamp |

## Native endpoint

Through the native Formester API, this operation is `GET /submissions` (base URL `https://app.formester.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-submissions.md) for the provider-specific parameters and requirements.

