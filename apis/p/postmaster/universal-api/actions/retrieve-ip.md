# Postmaster+: Retrieve IP

Retrieves IP details from the Postmaster+ API.

```
POST https://connect.mindcloud.co/v2/universal/apps/postmaster/actions/retrieve-ip/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Postmaster+ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/postmaster/actions/retrieve-ip/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/postmaster/actions/retrieve-ip/run', {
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
| `endDate` | string | no | Filter related domains until this date (Y-m-d). Maximum selected range is 90 days. |
| `id` | string | yes | The ULID of the IP. |
| `relatedDomainsPage` | number | no | The page number for related domain results. |
| `startDate` | string | no | Filter related domains from this date (Y-m-d). Maximum selected range is 90 days. |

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
| `compliance.isCompliant` | boolean | Whether the IP is compliant. |
| `createdAt` | string | Creation timestamp. |
| `description` | string | IP description. |
| `id` | string | IP ULID. |
| `team.name` | string | Owning team name. |
| `updatedAt` | string | Update timestamp. |
| `value` | string | IP value. |

## Native endpoint

Through the native Postmaster+ API, this operation is `GET /api/v1/ips/:id` (base URL `https://postmasterplus.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-ip.md) for the provider-specific parameters and requirements.

