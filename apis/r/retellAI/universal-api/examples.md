# Retell AI Universal API Examples

These examples use the MindCloud API key and Retell AI connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Voices

Retrieves voices from Retell AI.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/retellAI/actions/list-voices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/retellAI/actions/list-voices/run', {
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
      "accent": "string",
      "age": "string",
      "avatarUrl": "https://example.com",
      "gender": "string",
      "previewAudioUrl": "https://example.com",
      "provider": "string",
      "recommended": true,
      "standardVoiceType": "string",
      "voiceId": "string",
      "voiceName": "Ava Chen",
      "voiceType": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Voices action reference](actions/list-voices.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/retellAI/latest/actions/list-voices).

## Add Knowledge Base Sources

Adds sources to a knowledge base in Retell AI.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/retellAI/actions/add-knowledge-base-sources/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "knowledgeBaseId": "string",
    "knowledgeBaseTexts[].title": "string",
    "knowledgeBaseTexts[].text": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/retellAI/actions/add-knowledge-base-sources/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "knowledgeBaseId": "string",
      "knowledgeBaseTexts[].title": "string",
      "knowledgeBaseTexts[].text": "string"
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
      "enableAutoRefresh": true,
      "knowledgeBaseId": "string",
      "knowledgeBaseName": "Ava Chen",
      "knowledgeBaseSources": [
        {
          "filename": "Ava Chen",
          "fileUrl": "https://example.com",
          "sourceId": "string",
          "type": "string"
        }
      ],
      "lastRefreshedTimestamp": 1,
      "maxChunkSize": 1,
      "minChunkSize": 1,
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Add Knowledge Base Sources action reference](actions/add-knowledge-base-sources.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/retellAI/latest/actions/add-knowledge-base-sources).
