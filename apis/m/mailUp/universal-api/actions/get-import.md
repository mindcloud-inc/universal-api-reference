# MailUp: Get Import

Retrieves an import job from MailUp.

```
POST https://connect.mindcloud.co/v2/universal/apps/mailUp/actions/get-import/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MailUp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailUp/actions/get-import/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "idImport": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailUp/actions/get-import/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "idImport": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `idImport` | number | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "endDate": "string",
      "fieldSeparator": "string",
      "filename": "Ava Chen",
      "idGroups": [
        1
      ],
      "idImport": 1,
      "idList": 1,
      "ignoreDoubleQuotes": true,
      "ignoreFirstRow": true,
      "importAsUnsubscribed": true,
      "includePendingRecipients": true,
      "overwriteEmptyFields": true,
      "replaceExistingGroup": true,
      "rows": {},
      "sendConfirmationEmail": true,
      "startDate": "string",
      "statusCode": 1,
      "stopDate": "string",
      "textDelimiter": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `endDate` | string |  |
| `fieldSeparator` | string |  |
| `filename` | string |  |
| `idGroups` | array<number> |  |
| `idImport` | number |  |
| `idList` | number |  |
| `ignoreDoubleQuotes` | boolean |  |
| `ignoreFirstRow` | boolean |  |
| `importAsUnsubscribed` | boolean |  |
| `includePendingRecipients` | boolean |  |
| `overwriteEmptyFields` | boolean |  |
| `replaceExistingGroup` | boolean |  |
| `rows` | object |  |
| `sendConfirmationEmail` | boolean |  |
| `startDate` | string |  |
| `statusCode` | number |  |
| `stopDate` | string |  |
| `textDelimiter` | string |  |

## Native endpoint

Through the native MailUp API, this operation is `GET Console/Imports/:id_Import` (base URL `https://services.mailup.com/API/v1.1/Rest/ConsoleService.svc`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-import.md) for the provider-specific parameters and requirements.

