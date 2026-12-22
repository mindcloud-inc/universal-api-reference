# Google Forms: Update Form Info

Updates a form's title or description in Google Forms.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleForms/actions/update-form-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Forms `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleForms/actions/update-form-info/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleForms/actions/update-form-info/run', {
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
| `formId` | string | yes | The form identifier. |
| `title` | string | no | New visible form title. Include this or Description. |
| `description` | string | no | New form description. Include this or Title. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `updateMask` | string | no | Comma-separated Info fields to update, such as title,description. Defaults from provided fields when omitted. |
| `includeFormInResponse` | boolean | no | Return the updated form in the response. |
| `targetRevisionId` | string | no | Optional optimistic write-control revision ID; Google will transform against later edits when possible. |
| `requiredRevisionId` | string | no | Optional strict write-control revision ID; request fails if it is not current. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "writeControl": {
        "requiredRevisionId": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `writeControl.requiredRevisionId` | string |  |

## Native endpoint

Through the native Google Forms API, this operation is `POST /:formId:batchUpdate` (base URL `https://forms.googleapis.com/v1/forms`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-form-info.md) for the provider-specific parameters and requirements.

