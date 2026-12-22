# Moaform: List Form Responses

Retrieves responses for a form in Moaform.

```
POST https://connect.mindcloud.co/v2/universal/apps/moaform/actions/list-form-responses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Moaform `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moaform/actions/list-form-responses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "formId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moaform/actions/list-form-responses/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "formId": "string"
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
| `formId` | string | yes | Unique ID of the form. |
| `since` | string | no | Only return responses submitted after this timestamp. |
| `until` | string | no | Only return responses submitted before this timestamp. |
| `after` | string | no | Only return responses submitted after this response ID. |
| `before` | string | no | Only return responses submitted before this response ID. |
| `includedResponseIds` | string | no | Comma-separated response IDs to include. |
| `excludedResponseIds` | string | no | Comma-separated response IDs to exclude. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "items": [
        {
          "answers": [
            {
              "block": {
                "id": "string",
                "type": "string"
              },
              "type": "string"
            }
          ],
          "metadata": {
            "browser": "string",
            "device": "string",
            "operatingSystem": "string",
            "userAgent": "string"
          },
          "responseCode": "string",
          "responseId": "string",
          "startedAt": "2026-05-07T12:00:00.000Z",
          "submittedAt": "2026-05-07T12:00:00.000Z",
          "thankyou": {
            "id": "string",
            "url": "https://example.com"
          }
        }
      ],
      "pageCount": 1,
      "totalItems": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `items` | array<object> |  |
| `items[].answers` | array<object> |  |
| `items[].answers[].block` | object |  |
| `items[].answers[].block.id` | string |  |
| `items[].answers[].block.type` | string |  |
| `items[].answers[].type` | string |  |
| `items[].metadata` | object |  |
| `items[].metadata.browser` | string |  |
| `items[].metadata.device` | string |  |
| `items[].metadata.operatingSystem` | string |  |
| `items[].metadata.userAgent` | string |  |
| `items[].responseCode` | string |  |
| `items[].responseId` | string |  |
| `items[].startedAt` | date |  |
| `items[].submittedAt` | date |  |
| `items[].thankyou` | object |  |
| `items[].thankyou.id` | string |  |
| `items[].thankyou.url` | string |  |
| `pageCount` | number |  |
| `totalItems` | number |  |

## Native endpoint

Through the native Moaform API, this operation is `GET /forms/:formId/responses` (base URL `https://api.moaform.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-form-responses.md) for the provider-specific parameters and requirements.

