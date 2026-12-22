# Process Plan: List Process Template Headers With Primary Document As Text Values



```
POST https://connect.mindcloud.co/v2/universal/apps/processPlan/actions/list-process-template-headers-with-primary-document-as-text-values/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Process Plan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/processPlan/actions/list-process-template-headers-with-primary-document-as-text-values/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/processPlan/actions/list-process-template-headers-with-primary-document-as-text-values/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "text_value_list": [
        {
          "text": "string",
          "value": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `text_value_list[].text` | string |  |
| `text_value_list[].value` | string |  |

## Native endpoint

Through the native Process Plan API, this operation is `GET /process_template_header/list/with_primary_document/as_text_value` (base URL `https://apius0.processplan.com/api/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-process-template-headers-with-primary-document-as-text-values.md) for the provider-specific parameters and requirements.

