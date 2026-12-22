# BigML Universal API Examples

These examples use the MindCloud API key and BigML connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Sources

Retrieves sources from BigML.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bigML/actions/list-sources/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bigML/actions/list-sources/run', {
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
      "meta": {},
      "objects": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [List Sources action reference](actions/list-sources.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/bigML/latest/actions/list-sources).

## Create Dataset

Creates a dataset in BigML.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bigML/actions/create-dataset/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sourceId": "source/69cd1234abcd1234abcd1234"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bigML/actions/create-dataset/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sourceId": "source/69cd1234abcd1234abcd1234"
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
      "code": 1,
      "created": "string",
      "name": "Ava Chen",
      "resource": "string",
      "status": {},
      "updated": "string"
    }
  ],
  "meta": {}
}
```

See the full [Create Dataset action reference](actions/create-dataset.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/bigML/latest/actions/create-dataset).
