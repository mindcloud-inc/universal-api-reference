# Diffy: Set Baseline Image

Sets a baseline image in Diffy.

```
POST https://connect.mindcloud.co/v2/universal/apps/diffy/actions/set-baseline-image/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Diffy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/diffy/actions/set-baseline-image/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1,
    "screenshotId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/diffy/actions/set-baseline-image/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1,
      "screenshotId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `breakpoint` | string | no | Breakpoint for the baseline image. |
| `id` | number | yes | Project ID. |
| `screenshotId` | number | yes | Screenshot ID. |
| `url` | string | no | Production page URL for the baseline image. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Diffy API returns.

## Native endpoint

Through the native Diffy API, this operation is `PUT /projects/:id/set-base-line-image/:screenshot_id` (base URL `https://app.diffy.website/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/set-baseline-image.md) for the provider-specific parameters and requirements.

