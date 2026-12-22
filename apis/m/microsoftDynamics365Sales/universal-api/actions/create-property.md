# Microsoft Dynamics 365 Sales: Create Property



```
POST https://connect.mindcloud.co/v2/universal/apps/microsoftDynamics365Sales/actions/create-property/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft Dynamics 365 Sales `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftDynamics365Sales/actions/create-property/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fields": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoftDynamics365Sales/actions/create-property/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fields": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `recordId` | string | no | Optional deterministic GUID. Sent as grny_propertyid in the POST body; omit to let Dataverse assign an ID. |
| `fields` | object | yes | Required writable Dataverse columns by logical name, including grny_aspireid. Do not repeat grny_propertyid inside Fields; use Record ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "grny_propertyid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `grny_propertyid` | string | GUID of the created Dynamics record, returned by Prefer: return=representation. |

## Native endpoint

Through the native Microsoft Dynamics 365 Sales API, this operation is `POST /grny_properties` (base URL `{{credentials.environmentUrl}}/api/data/v9.2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-property.md) for the provider-specific parameters and requirements.

