# Google Forms: Get Form

Retrieves a form from Google Forms.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleForms/actions/get-form/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Forms `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleForms/actions/get-form/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "formId": "1FAIpQLSdExampleFormId"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleForms/actions/get-form/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "formId": "1FAIpQLSdExampleFormId"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `formId` | string | yes | The form identifier. Example: `1FAIpQLSdExampleFormId`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "formId": "string",
      "info": {
        "documentTitle": "string",
        "title": "string"
      },
      "publishSettings": {
        "publishState": {
          "isAcceptingResponses": true,
          "isPublished": true
        }
      },
      "responderUri": "string",
      "revisionId": "string",
      "settings": {
        "emailCollectionType": "ava@example.com"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `formId` | string |  |
| `info.documentTitle` | string |  |
| `info.title` | string |  |
| `publishSettings.publishState.isAcceptingResponses` | boolean |  |
| `publishSettings.publishState.isPublished` | boolean |  |
| `responderUri` | string |  |
| `revisionId` | string |  |
| `settings.emailCollectionType` | string |  |

## Native endpoint

Through the native Google Forms API, this operation is `GET /:formId` (base URL `https://forms.googleapis.com/v1/forms`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-form.md) for the provider-specific parameters and requirements.

