# smsmode: List Transfers



```
POST https://connect.mindcloud.co/v2/universal/apps/smsmode/actions/list-transfers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a smsmode `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smsmode/actions/list-transfers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organisationId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smsmode/actions/list-transfers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organisationId": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `organisationId` | string | yes | Organisation ID path parameter from the smsmode API route. |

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

Through the native smsmode API, this operation is `GET commons/v1/organisations/:organisationId/transfers` (base URL `https://rest.smsmode.com/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-transfers.md) for the provider-specific parameters and requirements.

