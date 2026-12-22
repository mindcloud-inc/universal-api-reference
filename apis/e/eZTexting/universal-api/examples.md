# EZ Texting Universal API Examples

These examples use the MindCloud API key and EZ Texting connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Credit Balance

Retrieves account credit balance from EZ Texting.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eZTexting/actions/get-credit-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eZTexting/actions/get-credit-balance/run', {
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
      "anytimeCredits": 1,
      "planCredits": 1,
      "totalCredits": 1
    }
  ],
  "meta": {}
}
```

See the full [Get Credit Balance action reference](actions/get-credit-balance.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/eZTexting/latest/actions/get-credit-balance).

## Add Contacts to Contact Group

Adds contacts to a contact group in EZ Texting.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eZTexting/actions/add-contacts-to-contact-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "phoneNumbers[]": "(737) 337-8315"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eZTexting/actions/add-contacts-to-contact-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "phoneNumbers[]": "(737) 337-8315"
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
      "value0": "string",
      "value1": "string",
      "value10": "string",
      "value2": "string",
      "value3": "string",
      "value4": "string",
      "value5": "string",
      "value6": "string",
      "value7": "string",
      "value8": "string",
      "value9": "string"
    }
  ],
  "meta": {}
}
```

See the full [Add Contacts to Contact Group action reference](actions/add-contacts-to-contact-group.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/eZTexting/latest/actions/add-contacts-to-contact-group).
