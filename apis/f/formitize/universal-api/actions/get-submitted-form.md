# Formitize: Get Submitted Form

Retrieves a submitted form from Formitize.

```
POST https://connect.mindcloud.co/v2/universal/apps/formitize/actions/get-submitted-form/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Formitize `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/formitize/actions/get-submitted-form/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/formitize/actions/get-submitted-form/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | no | Formitize submitted form ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attachments": {},
      "content": {},
      "count": "string",
      "dateModified": "string",
      "dateSubmitted": "string",
      "formDataLastSaved": "string",
      "formDateCreated": "string",
      "formID": "string",
      "jobID": "string",
      "modifiedBy": "string",
      "status": "string",
      "submittedFormID": "string",
      "title": "string",
      "userID": "string",
      "userName": "Ava Chen",
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attachments` | object |  |
| `content` | object |  |
| `count` | string |  |
| `dateModified` | string |  |
| `dateSubmitted` | string |  |
| `formDataLastSaved` | string |  |
| `formDateCreated` | string |  |
| `formID` | string |  |
| `jobID` | string |  |
| `modifiedBy` | string |  |
| `status` | string |  |
| `submittedFormID` | string |  |
| `title` | string |  |
| `userID` | string |  |
| `userName` | string |  |
| `version` | string |  |

## Native endpoint

Through the native Formitize API, this operation is `GET /form/submit/:id` (base URL `https://service.formitize.com/api/rest/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-submitted-form.md) for the provider-specific parameters and requirements.

