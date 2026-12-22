# WeBeHome Universal API Examples

These examples use the MindCloud API key and WeBeHome connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Customer Configuration



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weBeHome/actions/get-customer-configuration/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "HtmlTable": "no",
    "Heading": "Yes"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/weBeHome/actions/get-customer-configuration/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "HtmlTable": "no",
      "Heading": "Yes"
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
      "BUID": 1,
      "CDT": "string",
      "CID": 1,
      "CN": "string",
      "CoID": 1,
      "CRDT": "string",
      "DDT": "string",
      "DESCR": "string",
      "LID": 1,
      "RIP": "string",
      "TZ": 1
    }
  ],
  "meta": {}
}
```

See the full [Get Customer Configuration action reference](actions/get-customer-configuration.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/weBeHome/latest/actions/get-customer-configuration).

## Accept User Terms Of Service



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weBeHome/actions/accept-user-terms-of-service/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/weBeHome/actions/accept-user-terms-of-service/run', {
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
      "Created": "string"
    }
  ],
  "meta": {}
}
```

See the full [Accept User Terms Of Service action reference](actions/accept-user-terms-of-service.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/weBeHome/latest/actions/accept-user-terms-of-service).
