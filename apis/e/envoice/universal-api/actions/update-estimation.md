# Envoice: Update Estimation

Updates an existing estimation in Envoice.

```
POST https://connect.mindcloud.co/v2/universal/apps/envoice/actions/update-estimation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Envoice `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/envoice/actions/update-estimation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "clientId": 1,
    "currencyId": 1,
    "expiresOn": "2026-05-07T12:00:00.000Z",
    "id": 1,
    "issuedOn": "2026-05-07T12:00:00.000Z",
    "items": "string",
    "number": "string",
    "status": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/envoice/actions/update-estimation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "clientId": 1,
      "currencyId": 1,
      "expiresOn": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "issuedOn": "2026-05-07T12:00:00.000Z",
      "items": "string",
      "number": "string",
      "status": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `clientId` | number | yes | Client identifier for the estimation. |
| `currencyId` | number | yes | Currency identifier. |
| `expiresOn` | date | yes | Estimation expiration date. |
| `id` | number | yes | Estimation identifier. |
| `issuedOn` | date | yes | Estimation issue date. |
| `items` | string | yes | JSON array of estimation item objects. |
| `notes` | string | no | Internal estimation notes. |
| `number` | string | yes | Unique estimation number. |
| `paymentGateways` | string | no | JSON array of estimation payment gateway objects. |
| `status` | string | yes | Estimation status. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Client": {},
      "Id": 1,
      "Items": [
        {}
      ],
      "Number": "string",
      "Status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Client` | object | Estimation client. |
| `Id` | number | Estimation identifier. |
| `Items` | array<object> | Estimation line items. |
| `Number` | string | Estimation number. |
| `Status` | string | Estimation status. |

## Native endpoint

Through the native Envoice API, this operation is `POST estimation/update` (base URL `https://www.envoice.in/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-estimation.md) for the provider-specific parameters and requirements.

