# Aspire: Get Workers Comps

Retrieve a list of information related to workers' compensation.

```
POST https://connect.mindcloud.co/v2/universal/apps/aspire/actions/get-contact-types/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Aspire `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aspire/actions/get-contact-types/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aspire/actions/get-contact-types/run', {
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
| `$filter` | string | no | Use filter to refine the conditions that must be met in the data that is returned. In SQL this would be most similar to the WHERE clause. Example: You're searching for Contacts but only want to see the active employees. You might use this filter: "(Active eq true) and (ContactTypeName eq Employee)" |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdByUserID": 1,
      "createdByUserName": "Ava Chen",
      "createdDateTime": "string",
      "modifiedByUserID": {},
      "modifiedByUserName": {},
      "modifiedDateTime": "string",
      "workersCompCode": "string",
      "workersCompID": 1,
      "workersCompName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdByUserID` | number |  |
| `createdByUserName` | string |  |
| `createdDateTime` | string |  |
| `modifiedByUserID` | object |  |
| `modifiedByUserName` | object |  |
| `modifiedDateTime` | string |  |
| `workersCompCode` | string |  |
| `workersCompID` | number |  |
| `workersCompName` | string |  |

## Native endpoint

Through the native Aspire API, this operation is `GET WorkersComps` (base URL `https://{{credentials.environment}}.youraspire.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contact-types.md) for the provider-specific parameters and requirements.

