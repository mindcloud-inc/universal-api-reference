# 7shifts: Retrieve Labor Settings

Retrieves company labor settings from 7shifts.

```
POST https://connect.mindcloud.co/v2/universal/apps/shifts/actions/retrieve-labor-settings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 7shifts `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shifts/actions/retrieve-labor-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shifts/actions/retrieve-labor-settings/run', {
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
      "company_id": 1,
      "settings": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `company_id` | number |  |
| `settings` | object |  |

## Native endpoint

Through the native 7shifts API, this operation is `GET /v2/company/{company_id}/labor_settings` (base URL `https://api.7shifts.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-labor-settings.md) for the provider-specific parameters and requirements.

