# Senja Universal API Examples

These examples use the MindCloud API key and Senja connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Testimonials

Retrieves testimonials from your Senja project.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/senja/actions/list-testimonials/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/senja/actions/list-testimonials/run', {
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
      "testimonials": [
        {}
      ],
      "total": 1
    }
  ],
  "meta": {}
}
```

See the full [List Testimonials action reference](actions/list-testimonials.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/senja/latest/actions/list-testimonials).

## Create Testimonial

Creates a testimonial in your Senja project.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/senja/actions/create-testimonial/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/senja/actions/create-testimonial/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
  "data": [
    {
      "id": "string",
      "message": "string"
    }
  ],
  "meta": {}
}
```

See the full [Create Testimonial action reference](actions/create-testimonial.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/senja/latest/actions/create-testimonial).
