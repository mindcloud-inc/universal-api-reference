# SigParser: Split Email From MIME/EML



```
POST https://connect.mindcloud.co/v2/universal/apps/sigParser/actions/split-email-from-mime-eml/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SigParser `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sigParser/actions/split-email-from-mime-eml/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "mimeFile": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sigParser/actions/split-email-from-mime-eml/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "mimeFile": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `mimeFile` | file | yes | Upload the MIME or EML file contents for the email to split. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "CleanedBodyHtml": "string",
      "CleanedBodyPlain": "string",
      "Date": "string",
      "Emails": [
        {}
      ],
      "EmailTypes": [
        "ava@example.com"
      ],
      "Errors": [
        "string"
      ],
      "FullHtmlBody": "string",
      "FullPlainTextBody": "string",
      "Headers": {},
      "IsSpammyLookingEmailMessage": true,
      "IsSpammyLookingSender": true,
      "MsgType": "string",
      "Subject": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `CleanedBodyHtml` | string | Top email HTML body with signatures and reply chains removed. |
| `CleanedBodyPlain` | string | Top email body with signatures and reply chains removed. |
| `Date` | string | Email date returned by SigParser. |
| `Emails` | array<object> | Email messages extracted from the conversation, newest first. |
| `EmailTypes` | array<string> | Detected email classifications. |
| `Errors` | array<string> | Split or parsing errors returned by SigParser. |
| `FullHtmlBody` | string | Full HTML body. |
| `FullPlainTextBody` | string | Full plain-text body. |
| `Headers` | object | Parsed email headers. |
| `IsSpammyLookingEmailMessage` | boolean | Whether the email body looks spammy or machine-generated. |
| `IsSpammyLookingSender` | boolean | Whether the sender looks spammy. |
| `MsgType` | string | Message type for MSG inputs when available. |
| `Subject` | string | Email subject. |

## Native endpoint

Through the native SigParser API, this operation is `POST /api/Parse/Email/Message/MIME` (base URL `https://ipaas.sigparser.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/split-email-from-mime-eml.md) for the provider-specific parameters and requirements.

