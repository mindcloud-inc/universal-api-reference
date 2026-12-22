# Stripo Universal API Examples

These examples use the MindCloud API key and Stripo connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Validate Token

Validates a Stripo API token.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stripo/actions/validate-token/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stripo/actions/validate-token/run', {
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
      "protocolVersion": "string",
      "valid": true,
      "version": "string"
    }
  ],
  "meta": {}
}
```

See the full [Validate Token action reference](actions/validate-token.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/stripo/latest/actions/validate-token).

## Apply Email Translations JSON

Applies email translations from a JSON file in Stripo.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stripo/actions/apply-email-translations-json/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "file": "string",
    "id": 1,
    "targetLanguages[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stripo/actions/apply-email-translations-json/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "file": "string",
      "id": 1,
      "targetLanguages[]": ["string"]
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
      "success": true
    }
  ],
  "meta": {}
}
```

See the full [Apply Email Translations JSON action reference](actions/apply-email-translations-json.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/stripo/latest/actions/apply-email-translations-json).
