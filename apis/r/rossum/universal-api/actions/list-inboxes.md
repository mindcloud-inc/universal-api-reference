# Rossum: List Inboxes

Retrieves inboxes from Rossum.

```
POST https://connect.mindcloud.co/v2/universal/apps/rossum/actions/list-inboxes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rossum `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rossum/actions/list-inboxes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rossum/actions/list-inboxes/run', {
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
| `emailPrefix` | string | no | Filter inboxes by email prefix. |
| `ordering` | string | no | Ordering expression, for example name or -name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "pagination": {
        "next": {},
        "previous": {}
      },
      "results": [
        {
          "bounceDeletedAnnotations": true,
          "bounceEmailTo": {},
          "bounceEmailWithNoAttachments": true,
          "bouncePostponedAnnotations": true,
          "bounceUnprocessableAttachments": true,
          "dmarcCheckAction": "string",
          "email": "ava@example.com",
          "emailPrefix": "ava@example.com",
          "filters": {
            "documentRejectionConditions": {
              "enabled": true,
              "fileNameRegexes": [
                "Ava Chen"
              ],
              "fileSizeLessThanB": {},
              "mimeTypes": [
                "string"
              ],
              "resolutionLowerThanPx": [
                1
              ]
            }
          },
          "id": 1,
          "modifiedAt": {},
          "modifiedBy": {},
          "name": "Ava Chen",
          "queues": [
            "string"
          ],
          "url": "https://example.com"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `pagination.next` | object |  |
| `pagination.previous` | object |  |
| `results[].bounceDeletedAnnotations` | boolean |  |
| `results[].bounceEmailTo` | object |  |
| `results[].bounceEmailWithNoAttachments` | boolean |  |
| `results[].bouncePostponedAnnotations` | boolean |  |
| `results[].bounceUnprocessableAttachments` | boolean |  |
| `results[].dmarcCheckAction` | string |  |
| `results[].email` | string |  |
| `results[].emailPrefix` | string |  |
| `results[].filters.documentRejectionConditions.enabled` | boolean |  |
| `results[].filters.documentRejectionConditions.fileNameRegexes[]` | string |  |
| `results[].filters.documentRejectionConditions.fileSizeLessThanB` | object |  |
| `results[].filters.documentRejectionConditions.mimeTypes[]` | string |  |
| `results[].filters.documentRejectionConditions.resolutionLowerThanPx[]` | number |  |
| `results[].id` | number |  |
| `results[].modifiedAt` | object |  |
| `results[].modifiedBy` | object |  |
| `results[].name` | string |  |
| `results[].queues[]` | string |  |
| `results[].url` | string |  |

## Native endpoint

Through the native Rossum API, this operation is `GET /inboxes` (base URL `https://mindcloud.rossum.app/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-inboxes.md) for the provider-specific parameters and requirements.

