# ClearoutPhone Universal API Examples

These examples use the MindCloud API key and ClearoutPhone connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Available Credits

Retrieves the available credits from ClearoutPhone.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clearoutPhone/actions/get-available-credits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clearoutPhone/actions/get-available-credits/run', {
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
      "availableCredits": 1,
      "credits": {}
    }
  ],
  "meta": {}
}
```

See the full [Get Available Credits action reference](actions/get-available-credits.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/clearoutPhone/latest/actions/get-available-credits).

## Create Bulk Phone Number Validation

Creates a bulk phone number validation job in ClearoutPhone.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clearoutPhone/actions/create-bulk-phone-number-validation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "file": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clearoutPhone/actions/create-bulk-phone-number-validation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "file": "string"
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
      "listId": "string"
    }
  ],
  "meta": {}
}
```

See the full [Create Bulk Phone Number Validation action reference](actions/create-bulk-phone-number-validation.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/clearoutPhone/latest/actions/create-bulk-phone-number-validation).
