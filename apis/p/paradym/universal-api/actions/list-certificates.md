# Paradym: List Certificates

Retrieves a list of certificates from Paradym.

```
POST https://connect.mindcloud.co/v2/universal/apps/paradym/actions/list-certificates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Paradym `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/paradym/actions/list-certificates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/paradym/actions/list-certificates/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `certificateType` | string | no | Filter certificates by Paradym certificate type. One of: `0`, `1`. |
| `keyType` | string | no | Filter certificates by key type. One of: `0`, `1`. |
| `status` | string | no | Filter certificates by certificate status. One of: `0`, `1`, `2`, `3`, `4`, `5`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "certificate": "string",
          "createdAt": "string",
          "expiresAt": "string",
          "id": "string",
          "isExternallySigned": true,
          "keyType": "string",
          "status": "string",
          "subjectKeyIdentifier": "string",
          "type": "string",
          "updatedAt": "string"
        }
      ],
      "meta": {
        "filter": {
          "status": "string",
          "type": "string"
        },
        "page": {
          "maxSize": "string",
          "size": "string"
        },
        "sort": [
          {
            "id": "string"
          }
        ]
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].certificate` | string |  |
| `data[].createdAt` | string |  |
| `data[].expiresAt` | string |  |
| `data[].id` | string |  |
| `data[].isExternallySigned` | boolean |  |
| `data[].keyType` | string |  |
| `data[].status` | string |  |
| `data[].subjectKeyIdentifier` | string |  |
| `data[].type` | string |  |
| `data[].updatedAt` | string |  |
| `meta.filter.status` | string |  |
| `meta.filter.type` | string |  |
| `meta.page.maxSize` | string |  |
| `meta.page.size` | string |  |
| `meta.sort[].id` | string |  |

## Native endpoint

Through the native Paradym API, this operation is `GET /projects/:projectId/certificates` (base URL `https://api.paradym.id/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-certificates.md) for the provider-specific parameters and requirements.

