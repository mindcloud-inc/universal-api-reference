# Fleetworthy Universal API Examples

These examples use the MindCloud API key and Fleetworthy connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Person Metadata



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fleetworthy/actions/get-person-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fleetworthy/actions/get-person-metadata/run', {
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
      "regulatedDocumentStatuses": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [Get Person Metadata action reference](actions/get-person-metadata.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/fleetworthy/latest/actions/get-person-metadata).

## Create Person Regulated Document



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fleetworthy/actions/create-person-regulated-document/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "regulatedDocumentTypeId": "string",
    "documentDate": "2026-05-07T12:00:00.000Z",
    "regulatedDocumentStatusId": "string",
    "personId": "string",
    "isActive": "true",
    "locationId": "string",
    "objectId": "string",
    "parentObjectId": "string",
    "objectDisplayName": "Ava Chen",
    "setAsPrimary": "true",
    "metaData": "string",
    "file": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fleetworthy/actions/create-person-regulated-document/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "regulatedDocumentTypeId": "string",
      "documentDate": "2026-05-07T12:00:00.000Z",
      "regulatedDocumentStatusId": "string",
      "personId": "string",
      "isActive": "true",
      "locationId": "string",
      "objectId": "string",
      "parentObjectId": "string",
      "objectDisplayName": "Ava Chen",
      "setAsPrimary": "true",
      "metaData": "string",
      "file": "string"
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [],
  "meta": {}
}
```

See the full [Create Person Regulated Document action reference](actions/create-person-regulated-document.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/fleetworthy/latest/actions/create-person-regulated-document).
