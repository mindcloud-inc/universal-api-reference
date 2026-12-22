# Google Cloud Storage Universal API Examples

These examples use the MindCloud API key and Google Cloud Storage connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Buckets

Retrieves a list of buckets from Google Cloud Storage.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleCloudStorage/actions/list-buckets/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleCloudStorage/actions/list-buckets/run', {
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

Example response:

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "location": "string",
      "metageneration": "string",
      "name": "Ava Chen",
      "selfLink": "https://example.com",
      "storageClass": "string",
      "timeCreated": "2026-05-07T12:00:00.000Z",
      "updated": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

See the full [List Buckets action reference](actions/list-buckets.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/googleCloudStorage/latest/actions/list-buckets).

## Compose Object

Composes multiple objects into one in Google Cloud Storage.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleCloudStorage/actions/compose-object/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "destinationBucket": "string",
    "destinationObject": "string",
    "sourceObjects[]": [
      {}
    ],
    "sourceObjects[].name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleCloudStorage/actions/compose-object/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "destinationBucket": "string",
      "destinationObject": "string",
      "sourceObjects[]": [{}],
      "sourceObjects[].name": "Ava Chen"
    }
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
      "bucket": "string",
      "componentCount": 1,
      "contentType": "string",
      "generation": "string",
      "id": "string",
      "name": "Ava Chen",
      "size": "string"
    }
  ],
  "meta": {}
}
```

See the full [Compose Object action reference](actions/compose-object.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/googleCloudStorage/latest/actions/compose-object).
