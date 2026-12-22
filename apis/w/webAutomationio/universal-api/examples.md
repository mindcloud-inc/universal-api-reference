# WebAutomation.io Universal API Examples

These examples use the MindCloud API key and WebAutomation.io connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Extractors

Lists all extractors in your WebAutomation account.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webAutomationio/actions/list-extractors/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webAutomationio/actions/list-extractors/run', {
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

See the full [List Extractors action reference](actions/list-extractors.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/webAutomationio/latest/actions/list-extractors).

## Activate Extractor

Activates a specific extractor for use.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webAutomationio/actions/activate-extractor/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "extractorId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webAutomationio/actions/activate-extractor/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "extractorId": 1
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

See the full [Activate Extractor action reference](actions/activate-extractor.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/webAutomationio/latest/actions/activate-extractor).
