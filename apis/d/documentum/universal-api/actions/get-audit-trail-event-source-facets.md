# Documentum: Get Audit Trail Event Source Facets



```
POST https://connect.mindcloud.co/v2/universal/apps/documentum/actions/get-audit-trail-event-source-facets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Documentum `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/documentum/actions/get-audit-trail-event-source-facets/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/documentum/actions/get-audit-trail-event-source-facets/run', {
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
| `objectId` | string | yes | Documentum object ID whose audit facets should be returned. Example: `090000018000abcd`. |
| `allVersions` | boolean | no | When true, include all versions when grouping audit facets. Default: `true`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filter` | string | no | Optional audit filter expression. Example: `contains(event_name,'approve')`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "eventSource": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number | Audit count for the event source. |
| `eventSource` | string | Audit event source. |
| `title` | string | Event source facet label. |

## Native endpoint

Through the native Documentum API, this operation is `GET /repositories/{repositoryName}/objects/{objectId}/audit-trail-facets-by-event-source` (base URL `{{credentials.documentumRestBaseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-audit-trail-event-source-facets.md) for the provider-specific parameters and requirements.

