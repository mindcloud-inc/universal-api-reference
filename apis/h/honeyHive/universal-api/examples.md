# HoneyHive Universal API Examples

These examples use the MindCloud API key and HoneyHive connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Projects

Retrieves a list of projects from HoneyHive.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/honeyHive/actions/get-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/honeyHive/actions/get-projects/run', {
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
      "description": "string",
      "id": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

See the full [Get Projects action reference](actions/get-projects.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/honeyHive/latest/actions/get-projects).

## Add Datapoints

Adds datapoints to a dataset in HoneyHive.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/honeyHive/actions/add-datapoints/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "datasetId": "string",
    "project": "string",
    "data[]": [
      {}
    ],
    "mapping": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/honeyHive/actions/add-datapoints/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "datasetId": "string",
      "project": "string",
      "data[]": [{}],
      "mapping": {}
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
      "datapointIds": [
        "string"
      ],
      "inserted": 1
    }
  ],
  "meta": {}
}
```

See the full [Add Datapoints action reference](actions/add-datapoints.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/honeyHive/latest/actions/add-datapoints).
