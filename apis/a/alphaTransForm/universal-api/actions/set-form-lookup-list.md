# Alpha TransForm: Set Form Lookup List

Updates list field choices in Alpha TransForm.

```
POST https://connect.mindcloud.co/v2/universal/apps/alphaTransForm/actions/set-form-lookup-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Alpha TransForm `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/alphaTransForm/actions/set-form-lookup-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "formId": "string",
    "fieldName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/alphaTransForm/actions/set-form-lookup-list/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "formId": "string",
      "fieldName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `formId` | string | yes | Form definition id. |
| `fieldName` | string | yes | Field name of the List field. |
| `listdata[]` | array<string> | no | Choices for the list. Can either be JSON array with 'value' and optional 'text' property, or CRLF list with data in the form displayValue\|storedValue Accepts multiple values as an array. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Alpha TransForm API returns.

## Native endpoint

Through the native Alpha TransForm API, this operation is `POST /SetFormLookupList/:formId/:fieldName` (base URL `https://transform.alphasoftware.com/transformAPIVersion1.a5svc`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/set-form-lookup-list.md) for the provider-specific parameters and requirements.

