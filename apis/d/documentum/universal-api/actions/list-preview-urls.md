# Documentum: List Preview URLs



```
POST https://connect.mindcloud.co/v2/universal/apps/documentum/actions/list-preview-urls/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Documentum `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/documentum/actions/list-preview-urls/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/documentum/actions/list-preview-urls/run', {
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
| `objectId` | string | yes | Documentum object ID. Example: `090000018000abcd`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "entries": [
        {
          "content": {
            "url": "https://example.com"
          },
          "id": "string",
          "links": [
            {
              "href": "https://example.com",
              "rel": "https://example.com"
            }
          ],
          "title": "string",
          "url": "https://example.com"
        }
      ],
      "id": "string",
      "title": "string",
      "updated": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `entries[].content.url` | string | Preview content URL. |
| `entries[].id` | string | Preview URL entry identifier. |
| `entries[].links[].href` | string | Entry link URL. |
| `entries[].links[].rel` | string | Entry link relation. |
| `entries[].title` | string | Preview URL entry title. |
| `entries[].url` | string | Preview URL. |
| `id` | string | Feed identifier. |
| `title` | string | Feed title. |
| `updated` | date | Last update timestamp. |

## Native endpoint

Through the native Documentum API, this operation is `GET /repositories/{repositoryName}/objects/{objectId}/preview-urls-d2` (base URL `{{credentials.documentumRestBaseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-preview-urls.md) for the provider-specific parameters and requirements.

