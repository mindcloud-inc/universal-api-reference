# Typeform: Retrieve Custom Form Messages



```
POST https://connect.mindcloud.co/v2/universal/apps/typeform/actions/retrieve-custom-form-messages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Typeform `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/typeform/actions/retrieve-custom-form-messages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "formId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/typeform/actions/retrieve-custom-form-messages/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "formId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `formId` | string | yes | Typeform form identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "block": {
        "dropdownHint": "string",
        "dropdownPlaceholder": "string",
        "fileUploadChoose": "string",
        "fileUploadDrag": "string",
        "fileUploadUploadingProgress": "string",
        "legalAccept": "string",
        "legalReject": "string",
        "longtextHint": "string",
        "shortTextPlaceholder": "string"
      },
      "label": {
        "buttonHintDefault": "string",
        "buttonHintLongtext": "string",
        "buttonNoAnswerDefault": "string",
        "buttonOk": "string",
        "buttonSubmit": "string",
        "errorRequired": "string",
        "noDefault": "string",
        "warningConnection": "string",
        "yesDefault": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `block` | object | Custom block messages map. |
| `block.dropdownHint` | string | Dropdown hint text. |
| `block.dropdownPlaceholder` | string | Dropdown placeholder text. |
| `block.fileUploadChoose` | string | File upload choose prompt. |
| `block.fileUploadDrag` | string | File upload drag-and-drop prompt. |
| `block.fileUploadUploadingProgress` | string | File upload progress text. |
| `block.legalAccept` | string | Legal accept text. |
| `block.legalReject` | string | Legal reject text. |
| `block.longtextHint` | string | Long-text character hint. |
| `block.shortTextPlaceholder` | string | Short-text placeholder. |
| `label` | object | Custom label messages map. |
| `label.buttonHintDefault` | string | Default short-text button hint. |
| `label.buttonHintLongtext` | string | Long-text button hint. |
| `label.buttonNoAnswerDefault` | string | Default no-answer button label. |
| `label.buttonOk` | string | Ok button label. |
| `label.buttonSubmit` | string | Submit button label. |
| `label.errorRequired` | string | Required field validation message. |
| `label.noDefault` | string | Default No label. |
| `label.warningConnection` | string | Connection warning message. |
| `label.yesDefault` | string | Default Yes label. |

## Native endpoint

Through the native Typeform API, this operation is `GET /forms/:formId/messages` (base URL `https://api.typeform.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-custom-form-messages.md) for the provider-specific parameters and requirements.

