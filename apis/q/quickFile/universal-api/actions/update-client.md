# QuickFile: Update Client



```
POST https://connect.mindcloud.co/v2/universal/apps/quickFile/actions/update-client/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a QuickFile `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quickFile/actions/update-client/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "clientId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quickFile/actions/update-client/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "clientId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `clientId` | number | yes | QuickFile ClientID to update. |
| `companyName` | string | no | Updated client company or trading name. |
| `accountReference` | string | no | Updated external reference or short account code. |
| `city` | string | no | Updated town or city. |
| `addressLine1` | string | no | Updated first postal address line. |
| `postcode` | string | no | Updated postal or ZIP code. |
| `countryIso` | string | no | Updated two-letter ISO country code when supported. |
| `allowAttachPdf` | boolean | no | When true, keeps PDF email delivery enabled for this client. Default: `true`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "clientContactsUpdated": 1,
      "clientDetailsUpdated": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `clientContactsUpdated` | number | Count of contact rows updated by the request. |
| `clientDetailsUpdated` | boolean | Whether the supplier details payload was applied. |

## Native endpoint

Through the native QuickFile API, this operation is `POST /client/update` (base URL `https://api.quickfile.co.uk/1_2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-client.md) for the provider-specific parameters and requirements.

