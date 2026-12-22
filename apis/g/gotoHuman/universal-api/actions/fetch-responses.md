# gotoHuman: Fetch Responses

Retrieves past review responses from gotoHuman.

```
POST https://connect.mindcloud.co/v2/universal/apps/gotoHuman/actions/fetch-responses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a gotoHuman `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gotoHuman/actions/fetch-responses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "formId": "string",
    "fieldIds": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gotoHuman/actions/fetch-responses/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "formId": "string",
      "fieldIds": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `formId` | string | yes | The ID of the review template / form. |
| `fieldIds` | string | yes | Comma-separated field IDs to fetch. |
| `filterResponse` | string | no | Filter by review status: approved or rejected. |
| `groupByField` | boolean | no | Whether to group the responses by field. |
| `approvedValuesOnly` | boolean | no | Return only approved values. |
| `rejectedValuesOnly` | boolean | no | Return only rejected values. |
| `limit` | number | no | Maximum number of responses to return. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filterResponseValues` | string | no | URL-encoded JSON string array used to filter response values. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "fields": {},
      "respondedAt": "2026-05-07T12:00:00.000Z",
      "response": "string",
      "reviewId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date | When the review request was created. |
| `fields` | object | Field values for the reviewed content, including suggested and approved/rejected values. |
| `respondedAt` | date | When the review was answered. |
| `response` | string | The final human response such as approved or rejected. |
| `reviewId` | string | The review ID. |

## Native endpoint

Through the native gotoHuman API, this operation is `GET /fetchResponses` (base URL `https://api.gotohuman.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/fetch-responses.md) for the provider-specific parameters and requirements.

