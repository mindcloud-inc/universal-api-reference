# Société.com: Get Company Legal Information

Retrieves company legal information from Société.com.

```
POST https://connect.mindcloud.co/v2/universal/apps/socitcom/actions/get-company-legal-information/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Société.com `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/socitcom/actions/get-company-legal-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/socitcom/actions/get-company-legal-information/run', {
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
| `numid` | string | no | Company identifier accepted by Société.com (SIREN, SIRET, VAT, or Société.com company id). |

## Response

```json
{
  "success": true,
  "data": [
    {
      "infolegales": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `infolegales` | object | Canonical legal information object returned for the company. |

## Native endpoint

Through the native Société.com API, this operation is `GET /entreprise/:numid/infoslegales` (base URL `https://api.societe.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-company-legal-information.md) for the provider-specific parameters and requirements.

