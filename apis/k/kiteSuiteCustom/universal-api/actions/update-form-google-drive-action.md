# Kite Suite: Update Form Google Drive Action



```
POST https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/update-form-google-drive-action/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kite Suite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/update-form-google-drive-action/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "body": {},
    "id": "string",
    "actionName": "Ava Chen",
    "subFolderName": "Ava Chen",
    "isCreateSubFolder": true,
    "sendSubmissionFormat": "string",
    "selectedFields[]": [
      "string"
    ],
    "isDisabled": true
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/update-form-google-drive-action/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "body": {},
      "id": "string",
      "actionName": "Ava Chen",
      "subFolderName": "Ava Chen",
      "isCreateSubFolder": true,
      "sendSubmissionFormat": "string",
      "selectedFields[]": ["string"],
      "isDisabled": true
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `body` | object | yes | Request body |
| `id` | string | yes | ID of the Google Drive action to update. |
| `actionName` | string | yes | Updated name of the Google Drive action. |
| `subFolderName` | string | yes | Updated subfolder name. |
| `isCreateSubFolder` | boolean | yes | Updated flag to create a subfolder. |
| `sendSubmissionFormat` | string | yes | Updated submission format. |
| `selectedFields[]` | array | yes | Updated array of form element IDs to include in the upload. |
| `isDisabled` | boolean | yes | Flag to disable the action. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "value": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `value` | object | Updated form integration object. |

## Native endpoint

Through the native Kite Suite API, this operation is `PATCH /api/v1/form/integration/google-drive/actions/:id` (base URL `https://api.kitesuite.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-form-google-drive-action.md) for the provider-specific parameters and requirements.

