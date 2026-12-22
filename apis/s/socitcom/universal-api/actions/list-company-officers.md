# Société.com: List Company Officers

Retrieves company officers from Société.com.

```
POST https://connect.mindcloud.co/v2/universal/apps/socitcom/actions/list-company-officers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Société.com `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/socitcom/actions/list-company-officers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/socitcom/actions/list-company-officers/run', {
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
| `numid` | string | no | Company identifier or SIREN with officer data. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dirigeants": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dirigeants` | array<object> | Company officer records returned for the requested company. |

## Native endpoint

Through the native Société.com API, this operation is `GET /entreprise/:numid/dirigeants` (base URL `https://api.societe.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-company-officers.md) for the provider-specific parameters and requirements.

