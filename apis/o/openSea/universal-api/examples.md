# OpenSea Universal API Examples

These examples use the MindCloud API key and OpenSea connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Supported Chains Catalog

Retrieves supported chains from OpenSea.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openSea/actions/get-chains/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openSea/actions/get-chains/run', {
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
      "result": {}
    }
  ],
  "meta": {}
}
```

See the full [Get Supported Chains Catalog action reference](actions/get-chains.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/openSea/latest/actions/get-chains).

## Create Criteria Offer

Creates a criteria offer in OpenSea.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openSea/actions/post-criteria-offer-v2/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "protocolData": {},
    "criteria": {},
    "protocolAddress": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openSea/actions/post-criteria-offer-v2/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "protocolData": {},
      "criteria": {},
      "protocolAddress": "string"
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
      "result": {}
    }
  ],
  "meta": {}
}
```

See the full [Create Criteria Offer action reference](actions/post-criteria-offer-v2.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/openSea/latest/actions/post-criteria-offer-v2).
