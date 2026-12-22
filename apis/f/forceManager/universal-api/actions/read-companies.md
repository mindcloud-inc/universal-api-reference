# ForceManager: Read Companies

Retrieves companies from your ForceManager account.

```
POST https://connect.mindcloud.co/v2/universal/apps/forceManager/actions/read-companies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ForceManager `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/forceManager/actions/read-companies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/forceManager/actions/read-companies/run', {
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
      "cityName": "Ava Chen",
      "extId": "string",
      "id": 1,
      "name": "Ava Chen",
      "postcode": "string",
      "provinceName": "Ava Chen",
      "vatNumber": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cityName` | string | City name. |
| `extId` | string | External id of the account from a third-party system. |
| `id` | number | Unique identifier for the account. |
| `name` | string | Name of the account. |
| `postcode` | string | Postcode of the account. |
| `provinceName` | string | Province name. |
| `vatNumber` | string | Value Added Tax identification number of the account. |

## Native endpoint

Through the native ForceManager API, this operation is `GET /companies`. The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/read-companies.md) for the provider-specific parameters and requirements.

