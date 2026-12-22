# Good Grants: List fields

Retrieves fields from Good Grants.

```
POST https://connect.mindcloud.co/v2/universal/apps/goodGrants/actions/list-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Good Grants `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goodGrants/actions/list-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goodGrants/actions/list-fields/run', {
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
| `form` | string | no | Filter fields by form slug. |
| `page` | number | no | Page number greater than 0. |
| `perPage` | number | no | Results per page, between 1 and 100. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "applicantReadAccess": true,
      "applicantWriteAccess": true,
      "autoScoring": 1,
      "categories": [
        "string"
      ],
      "categoryCount": "string",
      "conditionalField": {},
      "created": "2026-05-07T12:00:00.000Z",
      "fileTypes": [
        "string"
      ],
      "form": {},
      "helpText": {},
      "hintText": {},
      "label": {},
      "order": 1,
      "protection": "string",
      "required": true,
      "resource": "string",
      "searchable": true,
      "season": {},
      "slug": "string",
      "tab": {},
      "title": {},
      "type": "string",
      "updated": "2026-05-07T12:00:00.000Z",
      "visibility": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `applicantReadAccess` | boolean |  |
| `applicantWriteAccess` | boolean |  |
| `autoScoring` | number |  |
| `categories` | array<string> |  |
| `categoryCount` | string |  |
| `conditionalField` | object |  |
| `created` | date |  |
| `fileTypes` | array<string> |  |
| `form` | object |  |
| `helpText` | object |  |
| `hintText` | object |  |
| `label` | object |  |
| `order` | number |  |
| `protection` | string |  |
| `required` | boolean |  |
| `resource` | string |  |
| `searchable` | boolean |  |
| `season` | object |  |
| `slug` | string |  |
| `tab` | object |  |
| `title` | object |  |
| `type` | string |  |
| `updated` | date |  |
| `visibility` | array<string> |  |

## Native endpoint

Through the native Good Grants API, this operation is `GET field` (base URL `https://api.cr4ce.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-fields.md) for the provider-specific parameters and requirements.

