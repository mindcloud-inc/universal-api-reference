# gotoHuman Universal API Examples

These examples use the MindCloud API key and gotoHuman connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Review Forms

Retrieves review templates from gotoHuman.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gotoHuman/actions/list-review-forms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gotoHuman/actions/list-review-forms/run', {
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
      "forms": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [List Review Forms action reference](actions/list-review-forms.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/gotoHuman/latest/actions/list-review-forms).

## Create Review Request

Creates a new review request in gotoHuman.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gotoHuman/actions/create-review-request/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "formId": "string",
    "fields": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gotoHuman/actions/create-review-request/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "formId": "string",
      "fields": "string"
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
      "extReviewerLinks": [
        {}
      ],
      "gthLink": "https://example.com",
      "reviewId": "string"
    }
  ],
  "meta": {}
}
```

See the full [Create Review Request action reference](actions/create-review-request.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/gotoHuman/latest/actions/create-review-request).
