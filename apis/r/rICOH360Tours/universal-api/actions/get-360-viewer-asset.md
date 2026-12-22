# RICOH360 Tours: Get 360 Viewer Asset



```
POST https://connect.mindcloud.co/v2/universal/apps/rICOH360Tours/actions/get-360-viewer-asset/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RICOH360 Tours `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rICOH360Tours/actions/get-360-viewer-asset/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contentId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rICOH360Tours/actions/get-360-viewer-asset/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contentId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contentId` | string | yes | Published content ID to generate a 360 viewer token for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "getPFViewerToken": {
          "token": "string"
        }
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.getPFViewerToken.token` | string | Viewer token returned by the RICOH360 GraphQL API. |

## Native endpoint

Through the native RICOH360 Tours API, this operation is `POST /graphql` (base URL `https://bbomwcm27nhalfwjvwzy6qbrim.appsync-api.us-west-2.amazonaws.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-360-viewer-asset.md) for the provider-specific parameters and requirements.

