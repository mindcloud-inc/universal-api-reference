# Jaicob Universal API Examples

These examples use the MindCloud API key and Jaicob connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Candidates



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jaicob/actions/list-candidates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jaicob/actions/list-candidates/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "applicantDetails": {},
      "certifications": [
        {}
      ],
      "description": "string",
      "educations": [
        {}
      ],
      "function": "string",
      "id": "string",
      "languages": [
        {}
      ],
      "skills": [
        {}
      ],
      "status": "string",
      "tags": [
        "string"
      ],
      "workExperiences": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [List Candidates action reference](actions/list-candidates.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/jaicob/latest/actions/list-candidates).

## Create Application



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jaicob/actions/create-application/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "vacancyId": "string",
    "applicantDetails": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jaicob/actions/create-application/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "vacancyId": "string",
      "applicantDetails": {}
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
      "id": "string"
    }
  ],
  "meta": {}
}
```

See the full [Create Application action reference](actions/create-application.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/jaicob/latest/actions/create-application).
