# Documentum: Get Native Annotations



```
POST https://connect.mindcloud.co/v2/universal/apps/documentum/actions/get-native-annotations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Documentum `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/documentum/actions/get-native-annotations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "repositoryName": "d2repo",
    "objectId": "090000018000abcd"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/documentum/actions/get-native-annotations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "repositoryName": "d2repo",
      "objectId": "090000018000abcd"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `repositoryName` | string | yes | Documentum repository name. Example: `d2repo`. |
| `objectId` | string | yes | Documentum document or task object ID. Example: `090000018000abcd`. |
| `inline` | boolean | no | When true, return annotation details inline. Default: `true`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "annotations": [
        {
          "content": "string",
          "id": "string",
          "type": "string"
        }
      ],
      "content": "string",
      "id": "string",
      "links": [
        {
          "href": "https://example.com",
          "rel": "https://example.com"
        }
      ],
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `annotations[].content` | string | Annotation content. |
| `annotations[].id` | string | Annotation identifier. |
| `annotations[].type` | string | Annotation type. |
| `content` | string | Native annotation content reference. |
| `id` | string | Document identifier. |
| `links[].href` | string | Annotation link URL. |
| `links[].rel` | string | Annotation link relation. |
| `title` | string | Document title. |

## Native endpoint

Through the native Documentum API, this operation is `GET /repositories/{repositoryName}/objects/{objectId}/native-annotations-for-collaboration-edit` (base URL `{{credentials.documentumRestBaseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-native-annotations.md) for the provider-specific parameters and requirements.

