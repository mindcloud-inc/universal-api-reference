# Tettra: Create Page

Creates a new page in Tettra.

```
POST https://connect.mindcloud.co/v2/universal/apps/tettra/actions/create-page/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tettra `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tettra/actions/create-page/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "body": "string",
    "title": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tettra/actions/create-page/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "body": "string",
      "title": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `body` | string | yes | Page content formatted as HTML. |
| `categoryId` | number | no | Category to publish the page to. |
| `subcategoryId` | number | no | Subcategory to publish the page to. |
| `title` | string | yes | Page title. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "pageId": 1,
      "pageUrl": "https://example.com",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `pageId` | number |  |
| `pageUrl` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native Tettra API, this operation is `POST /teams/85329/pages` (base URL `https://app.tettra.co/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-page.md) for the provider-specific parameters and requirements.

