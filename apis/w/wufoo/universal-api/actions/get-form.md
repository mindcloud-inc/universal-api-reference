# Wufoo: Get Form

Retrieves a form from Wufoo by identifier.

```
POST https://connect.mindcloud.co/v2/universal/apps/wufoo/actions/get-form/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wufoo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wufoo/actions/get-form/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "identifier": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wufoo/actions/get-form/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "identifier": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `identifier` | string | yes | The Wufoo form hash or URL slug, for example `z18tlglo01kf7h1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dateCreated": "string",
      "dateUpdated": "string",
      "description": "string",
      "email": "ava@example.com",
      "endDate": "string",
      "entryLimit": "string",
      "hash": "string",
      "isPublic": "string",
      "language": "string",
      "linkEntries": "https://example.com",
      "linkEntriesCount": "https://example.com",
      "linkFields": "https://example.com",
      "name": "Ava Chen",
      "redirectMessage": "string",
      "startDate": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dateCreated` | string | Form creation timestamp. |
| `dateUpdated` | string | Form update timestamp. |
| `description` | string | Form description text. |
| `email` | string | Notification email configured on the form. |
| `endDate` | string | Form end date and time. |
| `entryLimit` | string | Configured entry limit. |
| `hash` | string | Wufoo form hash identifier. |
| `isPublic` | string | Wufoo public visibility flag. |
| `language` | string | Form language. |
| `linkEntries` | string | API URL for the form entries. |
| `linkEntriesCount` | string | API URL for the form entry count. |
| `linkFields` | string | API URL for the form fields. |
| `name` | string | Wufoo form name. |
| `redirectMessage` | string | Success message shown after form submission. |
| `startDate` | string | Form start date and time. |
| `url` | string | Wufoo form URL slug. |

## Native endpoint

Through the native Wufoo API, this operation is `GET /forms/:identifier.json` (base URL `https://{{credentials.subdomain}}.wufoo.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-form.md) for the provider-specific parameters and requirements.

