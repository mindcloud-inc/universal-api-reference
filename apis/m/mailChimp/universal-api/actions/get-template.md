# Mailchimp: Get Template

Retrieves a template from Mailchimp.

```
POST https://connect.mindcloud.co/v2/universal/apps/mailChimp/actions/get-template/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mailchimp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailChimp/actions/get-template/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "template_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailChimp/actions/get-template/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "template_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `exclude_fields` | string | no |  |
| `fields` | string | no |  |
| `template_id` | string | yes | The unique ID for the template. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "category": "string",
      "contentType": "string",
      "createdBy": "string",
      "dateCreated": "string",
      "dateEdited": "string",
      "dragAndDrop": true,
      "editedBy": "string",
      "id": 1,
      "links": [
        [
          {}
        ]
      ],
      "name": "Ava Chen",
      "responsive": true,
      "shareUrl": "https://example.com",
      "thumbnail": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `category` | string |  |
| `contentType` | string |  |
| `createdBy` | string |  |
| `dateCreated` | string |  |
| `dateEdited` | string |  |
| `dragAndDrop` | boolean |  |
| `editedBy` | string |  |
| `id` | number |  |
| `links[]` | array<object> |  |
| `links[].href` | string |  |
| `links[].method` | string |  |
| `links[].rel` | string |  |
| `links[].targetSchema` | string |  |
| `name` | string |  |
| `responsive` | boolean |  |
| `shareUrl` | string |  |
| `thumbnail` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Mailchimp API, this operation is `GET templates/:template_id` (base URL `https://{{credentials.serverPrefix}}.api.mailchimp.com/3.0/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-template.md) for the provider-specific parameters and requirements.

