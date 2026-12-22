# IPInfo Universal API Examples

These examples use the MindCloud API key and IPInfo connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Lite My IP Details



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iPInfo/actions/get-lite-my-ip-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iPInfo/actions/get-lite-my-ip-details/run', {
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
      "asDomain": "string",
      "asn": "string",
      "asName": "Ava Chen",
      "continent": "string",
      "continentCode": "string",
      "country": "string",
      "countryCode": "string",
      "ip": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Lite My IP Details action reference](actions/get-lite-my-ip-details.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/iPInfo/latest/actions/get-lite-my-ip-details).

## Create IP Map



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iPInfo/actions/create-ip-map/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ipAddresses": "8.8.8.8\n1.1.1.1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iPInfo/actions/create-ip-map/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ipAddresses": "8.8.8.8\n1.1.1.1"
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
      "reportUrl": "https://example.com",
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Create IP Map action reference](actions/create-ip-map.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/iPInfo/latest/actions/create-ip-map).
