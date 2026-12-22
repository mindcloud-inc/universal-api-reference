# Postmaster+: Retrieve Domain

Retrieves domain details from the Postmaster+ API.

```
POST https://connect.mindcloud.co/v2/universal/apps/postmaster/actions/retrieve-domain/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Postmaster+ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/postmaster/actions/retrieve-domain/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/postmaster/actions/retrieve-domain/run', {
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
| `endDate` | string | no | Filter related IPs until this date (Y-m-d). Maximum selected range is 90 days. |
| `id` | string | yes | The ULID of the domain. |
| `relatedIpsPage` | number | no | The page number for related IP results. |
| `startDate` | string | no | Filter related IPs from this date (Y-m-d). Maximum selected range is 90 days. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "compliance": {
        "isCompliant": true
      },
      "createdAt": "string",
      "description": "string",
      "id": "string",
      "logo": "string",
      "team": {
        "name": "Ava Chen"
      },
      "updatedAt": "string",
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `compliance.isCompliant` | boolean | Whether the domain is compliant. |
| `createdAt` | string | Creation timestamp. |
| `description` | string | Domain description. |
| `id` | string | Domain ULID. |
| `logo` | string | Domain logo URL when available. |
| `team.name` | string | Owning team name. |
| `updatedAt` | string | Update timestamp. |
| `value` | string | Domain value. |

## Native endpoint

Through the native Postmaster+ API, this operation is `GET /api/v1/domains/:id` (base URL `https://postmasterplus.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-domain.md) for the provider-specific parameters and requirements.

