# Mailform Universal API Examples

These examples use the MindCloud API key and Mailform connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Current User



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailform/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailform/actions/get-current-user/run', {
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
  "data": [],
  "meta": {}
}
```

See the full [Get Current User action reference](actions/get-current-user.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/mailform/latest/actions/get-current-user).

## Create Order



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailform/actions/create-order/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "service": "USPS_FIRST_CLASS",
    "toName": "Frank White",
    "toAddress1": "607 North Avenue",
    "toCity": "Wakefield",
    "toState": "MA",
    "toPostcode": "01880",
    "toCountry": "US",
    "fromName": "Joe Green",
    "fromAddress1": "607 North Avenue",
    "fromCity": "Wakefield",
    "fromState": "MA",
    "fromPostcode": "01880",
    "fromCountry": "US"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailform/actions/create-order/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "service": "USPS_FIRST_CLASS",
      "toName": "Frank White",
      "toAddress1": "607 North Avenue",
      "toCity": "Wakefield",
      "toState": "MA",
      "toPostcode": "01880",
      "toCountry": "US",
      "fromName": "Joe Green",
      "fromAddress1": "607 North Avenue",
      "fromCity": "Wakefield",
      "fromState": "MA",
      "fromPostcode": "01880",
      "fromCountry": "US"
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

See the full [Create Order action reference](actions/create-order.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/mailform/latest/actions/create-order).
