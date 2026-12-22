# Instant Universal API Examples

These examples use the MindCloud API key and Instant connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Query Records

Retrieves records from Instant with an InstaQL query.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instant/actions/query-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/instant/actions/query-records/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": {}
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

See the full [Query Records action reference](actions/query-records.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/instant/latest/actions/query-records).

## Batch Transact Steps

Applies transaction steps to Instant records.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instant/actions/batch-transact-steps/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "steps[]": [
      [
        "string"
      ]
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/instant/actions/batch-transact-steps/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "steps[]": [["string"]]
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
      "tx-id": 1
    }
  ],
  "meta": {}
}
```

See the full [Batch Transact Steps action reference](actions/batch-transact-steps.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/instant/latest/actions/batch-transact-steps).
