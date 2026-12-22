# CastingWords Universal API Examples

These examples use the MindCloud API key and CastingWords connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Prepay Balance

Retrieves prepay balance from CastingWords.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/castingWords/actions/get-prepay-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/castingWords/actions/get-prepay-balance/run', {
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
      "balance": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Prepay Balance action reference](actions/get-prepay-balance.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/castingWords/latest/actions/get-prepay-balance).

## Add Extra Editing Upgrade

Updates a CastingWords order to add extra editing.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/castingWords/actions/add-extra-editing-upgrade/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "audiofile_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/castingWords/actions/add-extra-editing-upgrade/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "audiofile_id": "string"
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
      "message": "string"
    }
  ],
  "meta": {}
}
```

See the full [Add Extra Editing Upgrade action reference](actions/add-extra-editing-upgrade.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/castingWords/latest/actions/add-extra-editing-upgrade).
