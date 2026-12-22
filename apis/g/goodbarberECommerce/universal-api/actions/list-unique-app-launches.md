# Goodbarber eCommerce: List Unique App Launches



```
POST https://connect.mindcloud.co/v2/universal/apps/goodbarberECommerce/actions/list-unique-app-launches/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Goodbarber eCommerce `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goodbarberECommerce/actions/list-unique-app-launches/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goodbarberECommerce/actions/list-unique-app-launches/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `endDate` | string | no | End date (included) with format %Y-%m-%d . Defaults to yesterday. |
| `platform` | string | no | Target platform. Defaults to "all". |
| `startDate` | string | no | Start date (included) with format %Y-%m-%d . Defaults to one month ago. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "history": [
        {}
      ],
      "total_unique_launches": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `history` | array<object> | <div class="field_description">History of unique launches per day.</div> |
| `total_unique_launches` | number | <div class="field_description">Total number of unique app launches during the specified time interval.</div> |

## Native endpoint

Through the native Goodbarber eCommerce API, this operation is `GET /publicapi/v2/general/stats/:webzine_id/unique_launches/` (base URL `https://commerce.goodbarber.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-unique-app-launches.md) for the provider-specific parameters and requirements.

