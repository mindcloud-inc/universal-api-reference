# Deftform Universal API Examples

These examples use the MindCloud API key and Deftform connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Forms

Retrieves forms and fields from Deftform.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deftform/actions/list-forms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deftform/actions/list-forms/run', {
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
      "after_message": "string",
      "after_redirect_url": "https://example.com",
      "captcha": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "cta_label": "string",
      "description": "string",
      "fields": [
        {}
      ],
      "id": "string",
      "is_closed": true,
      "name": "Ava Chen",
      "seo_description": "string",
      "seo_title": "string",
      "show_formtitle": true,
      "slug": "string",
      "updated_at": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

See the full [List Forms action reference](actions/list-forms.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/deftform/latest/actions/list-forms).

## Add Form Response

Creates a form response in Deftform.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deftform/actions/add-form-response/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "formId": "string",
    "data": "[object Object]"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deftform/actions/add-form-response/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "formId": "string",
      "data": "[object Object]"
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
      "created_at": "2026-05-07T12:00:00.000Z",
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

See the full [Add Form Response action reference](actions/add-form-response.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/deftform/latest/actions/add-form-response).
