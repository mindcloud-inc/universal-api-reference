# Documentum: Run Query Form Search



```
POST https://connect.mindcloud.co/v2/universal/apps/documentum/actions/run-query-form-search/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Documentum `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/documentum/actions/run-query-form-search/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "repositoryName": "d2repo",
    "queryFormId": "090000018000feed",
    "queryRequest": "[object Object]"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/documentum/actions/run-query-form-search/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "repositoryName": "d2repo",
      "queryFormId": "090000018000feed",
      "queryRequest": "[object Object]"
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
| `queryFormId` | string | yes | D2 saved search query form ID. Example: `090000018000feed`. |
| `queryRequest` | object | yes | Query form search request JSON payload. Example: `[object Object]`. |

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
| `entries[].id` | string | Query result entry identifier. |
| `entries[].links[].href` | string | Query result link URL. |
| `entries[].links[].rel` | string | Query result link relation. |
| `entries[].properties.objectName` | string | Query result object name. |
| `entries[].properties.objectType` | string | Query result object type. |
| `entries[].title` | string | Query result title. |
| `entries[].updated` | date | Query result update timestamp. |
| `id` | string | Query result feed identifier. |
| `title` | string | Query result title. |
| `updated` | date | Last update timestamp. |

## Native endpoint

Through the native Documentum API, this operation is `POST /repositories/{repositoryName}/d2-saved-searches/queryforms/{queryFormId}/results` (base URL `{{credentials.documentumRestBaseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/run-query-form-search.md) for the provider-specific parameters and requirements.

