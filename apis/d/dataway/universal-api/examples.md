# Dataway Universal API Examples

These examples use the MindCloud API key and Dataway connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Balance

Retrieves the current vendor balance from Dataway.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataway/actions/get-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dataway/actions/get-balance/run', {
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
      "data": "string",
      "responseCode": "string",
      "responseDescription": "string",
      "responseMessage": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Balance action reference](actions/get-balance.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/dataway/latest/actions/get-balance).

## Vend Service

Creates a new vend transaction in Dataway.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataway/actions/vend-service/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "service_slug": "string",
    "biller_identifier": "string",
    "amount": "string",
    "reference": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dataway/actions/vend-service/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "service_slug": "string",
      "biller_identifier": "string",
      "amount": "string",
      "reference": "string"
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
      "data": {
        "amount": 1,
        "commission": 1,
        "date": "2026-05-07T12:00:00.000Z",
        "externalReference": "string",
        "extras": {},
        "reference": "string",
        "status": "string",
        "title": "string"
      },
      "responseCode": "string",
      "responseDescription": "string",
      "responseMessage": "string"
    }
  ],
  "meta": {}
}
```

See the full [Vend Service action reference](actions/vend-service.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/dataway/latest/actions/vend-service).
