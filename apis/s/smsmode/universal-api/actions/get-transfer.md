# smsmode: Get Transfer



```
POST https://connect.mindcloud.co/v2/universal/apps/smsmode/actions/get-transfer/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a smsmode `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smsmode/actions/get-transfer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organisationId": "string",
    "transferId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smsmode/actions/get-transfer/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organisationId": "string",
      "transferId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `organisationId` | string | yes | Organisation ID path parameter from the smsmode API route. |
| `transferId` | string | yes | Transfer ID path parameter from the smsmode API route. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amount": 1,
      "creationDate": "2026-05-07T12:00:00.000Z",
      "currency": "string",
      "description": "string",
      "href": "string",
      "organisationDestination": {
        "name": "Ava Chen",
        "organisationId": "string"
      },
      "organisationSource": {
        "name": "Ava Chen",
        "organisationId": "string"
      },
      "reference": "string",
      "transferId": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | number |  |
| `creationDate` | date |  |
| `currency` | string |  |
| `description` | string |  |
| `href` | string |  |
| `organisationDestination.name` | string |  |
| `organisationDestination.organisationId` | string |  |
| `organisationSource.name` | string |  |
| `organisationSource.organisationId` | string |  |
| `reference` | string |  |
| `transferId` | string |  |
| `type` | string |  |

## Native endpoint

Through the native smsmode API, this operation is `GET commons/v1/organisations/:organisationId/transfers/:transferId` (base URL `https://rest.smsmode.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-transfer.md) for the provider-specific parameters and requirements.

