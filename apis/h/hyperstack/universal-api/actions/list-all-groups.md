# Hyperstack Certificates: List All Groups



```
POST https://connect.mindcloud.co/v2/universal/apps/hyperstack/actions/list-all-groups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hyperstack Certificates `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hyperstack/actions/list-all-groups/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hyperstack/actions/list-all-groups/run', {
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
| `page` | number | yes | The page number for pagination. Default: `1`. |
| `page_size` | number | yes | The number of groups to return per page. Default: `50`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "groupCode": "string",
      "groupId": "string",
      "title": "string",
      "website": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string | Credential group description HTML. |
| `groupCode` | string | Credential group code. |
| `groupId` | string | Credential group identifier. |
| `title` | string | Credential group title. |
| `website` | string | Credential group website URL. |

## Native endpoint

Through the native Hyperstack Certificates API, this operation is `POST /groups/all` (base URL `https://api.thehyperstack.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-all-groups.md) for the provider-specific parameters and requirements.

