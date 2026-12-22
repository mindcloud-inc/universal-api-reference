# ID Analyzer Universal API Examples

These examples use the MindCloud API key and ID Analyzer connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List KYC Profiles

Retrieves KYC profiles from ID Analyzer.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iDAnalyzer/actions/list-kyc-profiles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iDAnalyzer/actions/list-kyc-profiles/run', {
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

See the full [List KYC Profiles action reference](actions/list-kyc-profiles.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/iDAnalyzer/latest/actions/list-kyc-profiles).

## Create a document template

Creates a document template in ID Analyzer.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iDAnalyzer/actions/create-a-document-template/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "content": "string",
    "name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iDAnalyzer/actions/create-a-document-template/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "content": "string",
      "name": "Ava Chen"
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

See the full [Create a document template action reference](actions/create-a-document-template.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/iDAnalyzer/latest/actions/create-a-document-template).
