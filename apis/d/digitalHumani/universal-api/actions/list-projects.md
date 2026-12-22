# Digital Humani: List Projects

Lists reforestation projects in Digital Humani.

```
POST https://connect.mindcloud.co/v2/universal/apps/digitalHumani/actions/list-projects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Digital Humani `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/digitalHumani/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/digitalHumani/actions/list-projects/run', {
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
      "id": "string",
      "name": "Ava Chen",
      "reforestationCompanyName_en": "Ava Chen",
      "reforestationProjectCountry_en": "string",
      "reforestationProjectDescription_en": "string",
      "reforestationProjectState_en": "string",
      "reforestationProjectWebsite_en": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `name` | string |  |
| `reforestationCompanyName_en` | string |  |
| `reforestationProjectCountry_en` | string |  |
| `reforestationProjectDescription_en` | string |  |
| `reforestationProjectState_en` | string |  |
| `reforestationProjectWebsite_en` | string |  |

## Native endpoint

Through the native Digital Humani API, this operation is `GET /project` (base URL `https://api.digitalhumani.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-projects.md) for the provider-specific parameters and requirements.

