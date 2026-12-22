# Dolibarr: List States

Retrieves a list of states from Dolibarr.

```
POST https://connect.mindcloud.co/v2/universal/apps/dolibarr/actions/list-states/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dolibarr `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dolibarr/actions/list-states/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dolibarr/actions/list-states/run', {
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
      "active": "string",
      "code": "string",
      "code_departement": "string",
      "id": "string",
      "name": "Ava Chen",
      "nom": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | string | Active flag. |
| `code` | string | State or department code. |
| `code_departement` | string | Department code. |
| `id` | string | Dolibarr state/department id. |
| `name` | string | State or department name. |
| `nom` | string | Localized state or department name. |

## Native endpoint

Through the native Dolibarr API, this operation is `GET /setup/dictionary/states` (base URL `https://mindcloud-dolibarr-0421.with7.dolicloud.com/api/index.php`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-states.md) for the provider-specific parameters and requirements.

