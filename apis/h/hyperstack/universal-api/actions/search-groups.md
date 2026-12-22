# Hyperstack Certificates: Search Groups



```
POST https://connect.mindcloud.co/v2/universal/apps/hyperstack/actions/search-groups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hyperstack Certificates `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hyperstack/actions/search-groups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "page": "1",
    "page_size": "50"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hyperstack/actions/search-groups/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "page": "1",
      "page_size": "50"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `keyword` | string | no | Search keyword matched against group titles. |
| `title` | string | no | Alias for keyword when filtering by group title. |
| `strict` | boolean | no | When true, require a contiguous phrase match. |
| `page` | number | yes | The page number for pagination. Default: `1`. |
| `page_size` | number | yes | The number of groups to return per page. Default: `50`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "groupCode": "string",
      "groupKey": "string",
      "lastModified": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string | ISO timestamp when the group was created. |
| `groupCode` | string | Credential group code. |
| `groupKey` | string | Credential group identifier. |
| `lastModified` | string | ISO timestamp when the group was last modified. |
| `title` | string | Credential group title. |

## Native endpoint

Through the native Hyperstack Certificates API, this operation is `POST /groups/search` (base URL `https://api.thehyperstack.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-groups.md) for the provider-specific parameters and requirements.

