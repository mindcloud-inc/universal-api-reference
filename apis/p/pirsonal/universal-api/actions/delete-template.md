# Pirsonal: Delete Template

Deletes an existing template from Pirsonal.

```
POST https://connect.mindcloud.co/v2/universal/apps/pirsonal/actions/delete-template/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pirsonal `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pirsonal/actions/delete-template/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "templateID": "string",
    "removeExternalFiles": "false"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pirsonal/actions/delete-template/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "templateID": "string",
      "removeExternalFiles": "false"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `templateID` | string | yes | ID of the template to delete. |
| `removeExternalFiles` | boolean | yes | Whether Pirsonal should remove external videos too, such as YouTube files. Default: `false`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "response": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `response` | string | Pirsonal delete response, normally OK. |

## Native endpoint

Through the native Pirsonal API, this operation is `POST /api` (base URL `https://app.pirsonal.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-template.md) for the provider-specific parameters and requirements.

