# Recommand: Update Company Identifier

Updates an existing company identifier in Recommand.

```
POST https://connect.mindcloud.co/v2/universal/apps/recommand/actions/update-company-identifier/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Recommand `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/recommand/actions/update-company-identifier/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyid": "string",
    "identifier": "string",
    "identifierid": "string",
    "scheme": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/recommand/actions/update-company-identifier/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "companyid": "string",
      "identifier": "string",
      "identifierid": "string",
      "scheme": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `companyid` | string | yes | companyId parameter. |
| `identifier` | string | yes | The value of the identifier |
| `identifierid` | string | yes | identifierId parameter. |
| `scheme` | string | yes | The scheme of the identifier |

## Response

```json
{
  "success": true,
  "data": [
    {
      "identifier": {
        "companyId": "string",
        "createdAt": "string",
        "id": "string",
        "identifier": "string",
        "scheme": "string",
        "updatedAt": "string"
      },
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `identifier` | object |  |
| `identifier.companyId` | string |  |
| `identifier.createdAt` | string |  |
| `identifier.id` | string |  |
| `identifier.identifier` | string |  |
| `identifier.scheme` | string |  |
| `identifier.updatedAt` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native Recommand API, this operation is `PUT /api/v1/companies/:companyId/identifiers/:identifierId` (base URL `https://app.recommand.eu`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-company-identifier.md) for the provider-specific parameters and requirements.

