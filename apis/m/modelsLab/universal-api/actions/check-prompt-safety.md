# ModelsLab: Check Prompt Safety

Checks a prompt for safety issues in ModelsLab.

```
POST https://connect.mindcloud.co/v2/universal/apps/modelsLab/actions/check-prompt-safety/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ModelsLab `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/modelsLab/actions/check-prompt-safety/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/modelsLab/actions/check-prompt-safety/run', {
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
| `prompt` | string | no | Prompt text to check for NSFW or CP content. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "filtered_prompt": "string",
      "is_cp": true,
      "is_nsfw": true,
      "original_prompt": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `filtered_prompt` | string |  |
| `is_cp` | boolean |  |
| `is_nsfw` | boolean |  |
| `original_prompt` | string |  |
| `status` | string |  |

## Native endpoint

Through the native ModelsLab API, this operation is `POST /check_nsfw_cp` (base URL `https://modelslab.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-prompt-safety.md) for the provider-specific parameters and requirements.

