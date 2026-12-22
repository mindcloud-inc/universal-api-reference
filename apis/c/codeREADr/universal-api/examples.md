# CodeREADr Universal API Examples

These examples use the MindCloud API key and CodeREADr connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Retrieve Limits

Retrieves API usage limits from CodeREADr.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/codeREADr/actions/retrieve-limits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/codeREADr/actions/retrieve-limits/run', {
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
      "_declaration": {
        "_attributes": {
          "encoding": "string",
          "version": "string"
        }
      },
      "xml": {
        "day": {
          "_attributes": {
            "left": "string",
            "limit": "string"
          }
        },
        "minute": {
          "_attributes": {
            "left": "string",
            "limit": "string"
          }
        },
        "status": {
          "_text": "string"
        }
      }
    }
  ],
  "meta": {}
}
```

See the full [Retrieve Limits action reference](actions/retrieve-limits.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/codeREADr/latest/actions/retrieve-limits).

## Add Question to Service

Adds a question to a scanning service in CodeREADr.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/codeREADr/actions/add-question-to-service/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "serviceId": "2231648",
    "questionId": "123456"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/codeREADr/actions/add-question-to-service/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "serviceId": "2231648",
      "questionId": "123456"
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
      "_declaration": {
        "_attributes": {
          "encoding": "string",
          "version": "string"
        }
      },
      "xml": {
        "status": {
          "_text": "string"
        }
      }
    }
  ],
  "meta": {}
}
```

See the full [Add Question to Service action reference](actions/add-question-to-service.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/codeREADr/latest/actions/add-question-to-service).
