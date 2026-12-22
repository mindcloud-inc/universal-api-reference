# TouchBasePro Universal API Examples

These examples use the MindCloud API key and TouchBasePro connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Validation Credit Balance

Retrieves validation credit balance from TouchBasePro.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/touchBasePro/actions/get-validation-credit-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/touchBasePro/actions/get-validation-credit-balance/run', {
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
      "creditCount": 1
    }
  ],
  "meta": {}
}
```

See the full [Get Validation Credit Balance action reference](actions/get-validation-credit-balance.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/touchBasePro/latest/actions/get-validation-credit-balance).

## Activate Webhook

Activates an existing webhook in TouchBasePro.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/touchBasePro/actions/activate-webhook/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/touchBasePro/actions/activate-webhook/run', {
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

See the full [Activate Webhook action reference](actions/activate-webhook.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/touchBasePro/latest/actions/activate-webhook).
