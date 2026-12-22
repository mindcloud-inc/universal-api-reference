# Koncile OCR: Delete Template



```
POST https://connect.mindcloud.co/v2/universal/apps/koncileOCR/actions/delete-template/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Koncile OCR `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/koncileOCR/actions/delete-template/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "template_id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/koncileOCR/actions/delete-template/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "template_id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `override` | boolean | no | Force deletion of documents inside this template when true. |
| `template_id` | number | yes | The template identifier to delete. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "success": true,
      "template_id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `success` | boolean | Whether the delete request succeeded. |
| `template_id` | number | The deleted template identifier. |

## Native endpoint

Through the native Koncile OCR API, this operation is `DELETE /delete_template` (base URL `https://api.koncile.ai/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-template.md) for the provider-specific parameters and requirements.

