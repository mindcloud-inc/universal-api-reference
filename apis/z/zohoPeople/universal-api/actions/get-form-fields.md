# Zoho People: Get Form Fields

Retrieves fields for a Zoho People form.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoPeople/actions/get-form-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho People `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoPeople/actions/get-form-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "formLinkName": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoPeople/actions/get-form-fields/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "formLinkName": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `formLinkName` | string | yes | Zoho People formLinkName. Example: employee. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "autofillvalue": "string",
      "comptype": "string",
      "description": "string",
      "descriptionType": 1,
      "displayname": "Ava Chen",
      "displayType": "string",
      "formcomponentid": 1,
      "ismandatory": true,
      "isPrimary": true,
      "labelname": "Ava Chen",
      "maxLength": 1,
      "options": {},
      "referedFieldId": 1,
      "referedFieldName": "Ava Chen",
      "referedFormId": 1,
      "referedFormName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `autofillvalue` | string |  |
| `comptype` | string |  |
| `description` | string |  |
| `descriptionType` | number |  |
| `displayname` | string |  |
| `displayType` | string |  |
| `formcomponentid` | number |  |
| `ismandatory` | boolean |  |
| `isPrimary` | boolean |  |
| `labelname` | string |  |
| `maxLength` | number |  |
| `options` | object |  |
| `referedFieldId` | number |  |
| `referedFieldName` | string |  |
| `referedFormId` | number |  |
| `referedFormName` | string |  |

## Native endpoint

Through the native Zoho People API, this operation is `GET /api/forms/:formLinkName/components` (base URL `https://people.zoho.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-form-fields.md) for the provider-specific parameters and requirements.

