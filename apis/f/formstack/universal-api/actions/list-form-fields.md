# Formstack: List Form Fields

Retrieves fields for a form from Formstack.

```
POST https://connect.mindcloud.co/v2/universal/apps/formstack/actions/list-form-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Formstack `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/formstack/actions/list-form-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "formId": "6457226"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/formstack/actions/list-form-fields/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "formId": "6457226"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `formId` | number | yes | The ID of the form. Example: `6457226`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {
        "confirmationText": "string",
        "hideInputCharacters": true,
        "maxLength": 1,
        "minLength": 1,
        "placeholder": "string",
        "removeDataFromEmailsAndExports": true,
        "requireConfirmation": true,
        "restrictDataAccess": true
      },
      "columnSpan": 1,
      "defaultValue": "string",
      "displayOrder": 1,
      "hidden": true,
      "hideLabel": true,
      "id": 1,
      "label": "string",
      "labelKey": "string",
      "language": "string",
      "readOnly": true,
      "required": true,
      "supportingText": "string",
      "type": "string",
      "unique": true,
      "useCallout": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes.confirmationText` | string |  |
| `attributes.hideInputCharacters` | boolean |  |
| `attributes.maxLength` | number |  |
| `attributes.minLength` | number |  |
| `attributes.placeholder` | string |  |
| `attributes.removeDataFromEmailsAndExports` | boolean |  |
| `attributes.requireConfirmation` | boolean |  |
| `attributes.restrictDataAccess` | boolean |  |
| `columnSpan` | number |  |
| `defaultValue` | string |  |
| `displayOrder` | number |  |
| `hidden` | boolean |  |
| `hideLabel` | boolean |  |
| `id` | number |  |
| `label` | string |  |
| `labelKey` | string |  |
| `language` | string |  |
| `readOnly` | boolean |  |
| `required` | boolean |  |
| `supportingText` | string |  |
| `type` | string |  |
| `unique` | boolean |  |
| `useCallout` | boolean |  |

## Native endpoint

Through the native Formstack API, this operation is `GET /forms/:formId/fields` (base URL `https://www.formstack.com/api/v2025`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-form-fields.md) for the provider-specific parameters and requirements.

