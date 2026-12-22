# Documentum: Run Quick Search



```
POST https://connect.mindcloud.co/v2/universal/apps/documentum/actions/run-quick-search/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Documentum `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/documentum/actions/run-quick-search/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "repositoryName": "d2repo",
    "searchRequest": "[object Object]"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/documentum/actions/run-quick-search/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "repositoryName": "d2repo",
      "searchRequest": "[object Object]"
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
| `searchRequest` | object | yes | Quick search request JSON payload. Example: `[object Object]`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "entries": [
        {
          "id": "string",
          "links": [
            {
              "href": "https://example.com",
              "rel": "https://example.com"
            }
          ],
          "properties": {
            "objectName": "Ava Chen",
            "objectType": "string"
          },
          "title": "string",
          "updated": "2026-05-07T12:00:00.000Z"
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
| `entries[].id` | string | Search result entry identifier. |
| `entries[].links[].href` | string | Search result link URL. |
| `entries[].links[].rel` | string | Search result link relation. |
| `entries[].properties.objectName` | string | Search result object name. |
| `entries[].properties.objectType` | string | Search result object type. |
| `entries[].title` | string | Search result title. |
| `entries[].updated` | date | Search result update timestamp. |
| `id` | string | Search result identifier. |
| `title` | string | Search result title. |
| `updated` | date | Last update timestamp. |

## Native endpoint

Through the native Documentum API, this operation is `POST /repositories/{repositoryName}/quickSearch` (base URL `{{credentials.documentumRestBaseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/run-quick-search.md) for the provider-specific parameters and requirements.

