# ServiceTitan: Create GL Account

Creates a new General Ledger account

```
POST https://connect.mindcloud.co/v1/universal/servicetitan/latest/actions/create-gl-account
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and pass a ServiceTitan `connectionId` ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v1/universal/servicetitan/latest/actions/create-gl-account" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "$CONNECTION_ID"
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v1/universal/servicetitan/latest/actions/create-gl-account', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments are sent as JSON body fields ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | no |  |
| `number` | string | no |  |
| `description` | string | no |  |
| `type` | string | no |  |
| `subtype` | string | no |  |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `externalId` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "createdOn": "string",
      "defaultAccountType": {},
      "description": "string",
      "externalId": {},
      "id": 1,
      "isIntacctBankAccount": true,
      "isIntacctGlGroup": true,
      "isIntacctGroup": true,
      "modifiedOn": "string",
      "name": "Ava Chen",
      "number": "string",
      "source": "string",
      "subtype": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `createdOn` | string |  |
| `defaultAccountType` | object |  |
| `description` | string |  |
| `externalId` | object |  |
| `id` | number |  |
| `isIntacctBankAccount` | boolean |  |
| `isIntacctGlGroup` | boolean |  |
| `isIntacctGroup` | boolean |  |
| `modifiedOn` | string |  |
| `name` | string |  |
| `number` | string |  |
| `source` | string |  |
| `subtype` | string |  |
| `type` | string |  |

## Native endpoint

Through the native ServiceTitan API, this operation is `POST accounting/v2/tenant/{{credentials.tenant}}/gl-accounts` (base URL `https://{{credentials.baseUrl}}/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-gl-account.md) for the provider-specific parameters and requirements.

