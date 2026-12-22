# eSign Genie: Get Templates by Template IDs

Retrieves templates from eSign Genie by template ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/eSignGenie/actions/get-templates-by-template-i-ds/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a eSign Genie `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eSignGenie/actions/get-templates-by-template-i-ds/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eSignGenie/actions/get-templates-by-template-i-ds/run', {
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
      "result": "string",
      "totalTemplates": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `result` | string |  |
| `totalTemplates` | number |  |

## Native endpoint

Through the native eSign Genie API, this operation is `POST /templates/templateDetails` (base URL `https://na1.foxitesign.foxit.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-templates-by-template-i-ds.md) for the provider-specific parameters and requirements.

