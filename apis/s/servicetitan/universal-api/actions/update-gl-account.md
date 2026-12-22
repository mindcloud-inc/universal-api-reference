# ServiceTitan: Update GL Account

Updates General Ledger account.

```
POST https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/update-gl-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ServiceTitan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/update-gl-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/update-gl-account/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | no |  |
| `number` | string | no |  |
| `description` | string | no |  |
| `type` | string | no |  |
| `subtype` | string | no |  |
| `id` | string | yes | Long integer id of the General Ledger account to be updated |
| `active` | boolean | no |  |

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

Through the native ServiceTitan API, this operation is `PATCH accounting/v2/tenant/{{credentials.tenant}}/gl-accounts/:id` (base URL `https://{{credentials.baseUrl}}/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-gl-account.md) for the provider-specific parameters and requirements.

