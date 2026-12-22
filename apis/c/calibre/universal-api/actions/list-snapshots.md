# Calibre: List Snapshots

Retrieves snapshots for a site from Calibre.

```
POST https://connect.mindcloud.co/v2/universal/apps/calibre/actions/list-snapshots/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Calibre `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/calibre/actions/list-snapshots/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "variables.site": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/calibre/actions/list-snapshots/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "variables.site": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `variables.site` | string | yes | Site slug, found in site settings. |
| `variables.first` | number | no | Maximum number of snapshots to return. Default: `20`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "organisation": {
        "site": {
          "snapshotsList": {
            "nodes": [
              {
                "client": "string",
                "createdAt": "2026-05-07T12:00:00.000Z",
                "htmlUrl": "https://example.com",
                "id": "string",
                "iid": 1,
                "ref": "string",
                "status": "string",
                "updatedAt": "2026-05-07T12:00:00.000Z",
                "uuid": "string"
              }
            ],
            "pageInfo": {
              "endCursor": "string",
              "hasNextPage": true,
              "hasPreviousPage": true,
              "startCursor": "string"
            }
          }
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
| `organisation.site.snapshotsList.nodes[].client` | string |  |
| `organisation.site.snapshotsList.nodes[].createdAt` | date |  |
| `organisation.site.snapshotsList.nodes[].htmlUrl` | string |  |
| `organisation.site.snapshotsList.nodes[].id` | string |  |
| `organisation.site.snapshotsList.nodes[].iid` | number |  |
| `organisation.site.snapshotsList.nodes[].ref` | string |  |
| `organisation.site.snapshotsList.nodes[].status` | string |  |
| `organisation.site.snapshotsList.nodes[].updatedAt` | date |  |
| `organisation.site.snapshotsList.nodes[].uuid` | string |  |
| `organisation.site.snapshotsList.pageInfo.endCursor` | string |  |
| `organisation.site.snapshotsList.pageInfo.hasNextPage` | boolean |  |
| `organisation.site.snapshotsList.pageInfo.hasPreviousPage` | boolean |  |
| `organisation.site.snapshotsList.pageInfo.startCursor` | string |  |

## Native endpoint

Through the native Calibre API, this operation is `POST /graphql` (base URL `https://api.calibreapp.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-snapshots.md) for the provider-specific parameters and requirements.

