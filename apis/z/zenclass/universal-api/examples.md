# Zenclass Universal API Examples

These examples use the MindCloud API key and Zenclass connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get school

Retrieves your school details from Zenclass.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zenclass/actions/get-school/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zenclass/actions/get-school/run', {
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
      "created_at": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "id": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

See the full [Get school action reference](actions/get-school.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/zenclass/latest/actions/get-school).

## Change course tariff

Updates a student's course tariff in Zenclass.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zenclass/actions/change-course-tariff/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "courseId": "string",
    "email": "ava@example.com",
    "tariffId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zenclass/actions/change-course-tariff/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "courseId": "string",
      "email": "ava@example.com",
      "tariffId": "string"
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
      "status": true
    }
  ],
  "meta": {}
}
```

See the full [Change course tariff action reference](actions/change-course-tariff.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/zenclass/latest/actions/change-course-tariff).
