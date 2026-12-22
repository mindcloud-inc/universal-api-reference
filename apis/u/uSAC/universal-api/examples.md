# USAC Universal API Examples

These examples use the MindCloud API key and USAC connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Datasets



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uSAC/actions/list-datasets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uSAC/actions/list-datasets/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [
    {
      "classification": {
        "categories": [
          "string"
        ],
        "domainCategory": "string",
        "domainMetadata": [
          {
            "key": "string",
            "value": "string"
          }
        ],
        "domainTags": [
          "string"
        ]
      },
      "creator": {
        "displayName": "Ava Chen",
        "id": "string",
        "userType": "string"
      },
      "link": "https://example.com",
      "metadata": {
        "domain": "string",
        "license": "string"
      },
      "owner": {
        "displayName": "Ava Chen",
        "id": "string",
        "userType": "string"
      },
      "permalink": "https://example.com",
      "resource": {
        "attribution": "string",
        "attributionLink": "https://example.com",
        "blobMimeType": "string",
        "columnsDatatype": [
          "string"
        ],
        "columnsDescription": [
          "string"
        ],
        "columnsFieldName": [
          "Ava Chen"
        ],
        "columnsFormat": [
          {
            "precision": "string"
          }
        ],
        "columnsName": [
          "Ava Chen"
        ],
        "contactEmail": "ava@example.com",
        "createdAt": "2026-05-07T12:00:00.000Z",
        "dataUpdatedAt": "2026-05-07T12:00:00.000Z",
        "description": "string",
        "downloadCount": 1,
        "hideFromDataJson": true,
        "id": "string",
        "lensDisplayType": "string",
        "lensViewType": "string",
        "locked": true,
        "metadataUpdatedAt": "2026-05-07T12:00:00.000Z",
        "name": "Ava Chen",
        "pageViews": {
          "pageViewsLastMonth": 1,
          "pageViewsLastMonthLog": 1,
          "pageViewsLastWeek": 1,
          "pageViewsLastWeekLog": 1,
          "pageViewsTotal": 1,
          "pageViewsTotalLog": 1
        },
        "provenance": "string",
        "publicationDate": "2026-05-07T12:00:00.000Z",
        "resourceName": "Ava Chen",
        "type": "string",
        "updatedAt": "2026-05-07T12:00:00.000Z"
      }
    }
  ],
  "meta": {}
}
```

See the full [List Datasets action reference](actions/list-datasets.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/uSAC/latest/actions/list-datasets).
