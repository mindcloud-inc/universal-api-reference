# SimpleLocalize Universal API Examples

These examples use the MindCloud API key and SimpleLocalize connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Project Details

Retrieves project details from SimpleLocalize.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/simpleLocalize/actions/get-project-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/simpleLocalize/actions/get-project-details/run', {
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
      "createdAt": "string",
      "customers": [
        {}
      ],
      "environments": [
        {}
      ],
      "hostingResources": [
        {}
      ],
      "keys": 1,
      "languages": [
        {}
      ],
      "lastActivityAt": "string",
      "lastEditedAt": "string",
      "name": "Ava Chen",
      "namespaces": [
        {}
      ],
      "projectToken": "string",
      "translatedKeysByLanguage": {},
      "translatedPercentage": 1,
      "unpublishedChanges": 1
    }
  ],
  "meta": {}
}
```

See the full [Get Project Details action reference](actions/get-project-details.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/simpleLocalize/latest/actions/get-project-details).

## Auto-Translate Text

Creates an auto-translation job for text in SimpleLocalize.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/simpleLocalize/actions/auto-translate-text/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "targetLanguage": "string",
    "translationProvider": "DEEPL",
    "sourceText": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/simpleLocalize/actions/auto-translate-text/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "targetLanguage": "string",
      "translationProvider": "DEEPL",
      "sourceText": "string"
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
      "translatedText": "string"
    }
  ],
  "meta": {}
}
```

See the full [Auto-Translate Text action reference](actions/auto-translate-text.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/simpleLocalize/latest/actions/auto-translate-text).
