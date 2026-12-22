# PDF API Hub Universal API Examples

These examples use the MindCloud API key and PDF API Hub connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Extract Text From URL



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pDFAPIHub/actions/extract-text-from-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileUrl": "https://www.adobe.com/support/products/enterprise/knowledgecenter/media/c4611_sample_explain.pdf"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pDFAPIHub/actions/extract-text-from-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileUrl": "https://www.adobe.com/support/products/enterprise/knowledgecenter/media/c4611_sample_explain.pdf"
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
      "filename": "Ava Chen",
      "metadata": {},
      "pages": 1,
      "source": "string",
      "text": "string"
    }
  ],
  "meta": {}
}
```

See the full [Extract Text From URL action reference](actions/extract-text-from-url.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/pDFAPIHub/latest/actions/extract-text-from-url).

## Fill PDF



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pDFAPIHub/actions/fill-pdf/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "templateId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pDFAPIHub/actions/fill-pdf/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "templateId": "string"
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [],
  "meta": {}
}
```

See the full [Fill PDF action reference](actions/fill-pdf.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/pDFAPIHub/latest/actions/fill-pdf).
