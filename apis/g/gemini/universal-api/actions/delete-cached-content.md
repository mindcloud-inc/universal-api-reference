# Gemini: Delete Cached Content

Deletes a cached content resource from Gemini.

```
POST https://connect.mindcloud.co/v2/universal/apps/gemini/actions/delete-cached-content/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Gemini `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gemini/actions/delete-cached-content/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "cachedContentId": "w4i6kbw9vhe4uwdhammcobg657xjz3z5ode0lzks"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gemini/actions/delete-cached-content/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "cachedContentId": "w4i6kbw9vhe4uwdhammcobg657xjz3z5ode0lzks"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cachedContentId` | string | yes | Cached content ID segment (without `cachedContents/` prefix). Example: `w4i6kbw9vhe4uwdhammcobg657xjz3z5ode0lzks`. |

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
| `value` | object | Empty object returned by Gemini when cached content is deleted successfully. |

## Native endpoint

Through the native Gemini API, this operation is `DELETE v1beta/cachedContents/:cachedContentId` (base URL `https://generativelanguage.googleapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-cached-content.md) for the provider-specific parameters and requirements.

