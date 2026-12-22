# Agent.ai Universal API Examples

These examples use the MindCloud API key and Agent.ai connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Web Page Content

Retrieves web page text from Agent.ai by URL or domain.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agentai/actions/get-web-page-content/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/agentai/actions/get-web-page-content/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com"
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
      "metadata": {},
      "response": "string",
      "status": 1
    }
  ],
  "meta": {}
}
```

See the full [Get Web Page Content action reference](actions/get-web-page-content.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/agentai/latest/actions/get-web-page-content).

## Convert Text To Speech

Creates a speech audio file from text in Agent.ai.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agentai/actions/convert-text-to-speech/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "textToSpeech": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/agentai/actions/convert-text-to-speech/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "textToSpeech": "string"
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
      "response": "string",
      "status": 1
    }
  ],
  "meta": {}
}
```

See the full [Convert Text To Speech action reference](actions/convert-text-to-speech.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/agentai/latest/actions/convert-text-to-speech).
