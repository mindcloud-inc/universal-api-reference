# Postmaster+: Retrieve Domain Feed

Retrieves feed items for a domain in Postmaster+.

```
POST https://connect.mindcloud.co/v2/universal/apps/postmaster/actions/retrieve-domain-feed/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Postmaster+ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/postmaster/actions/retrieve-domain-feed/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/postmaster/actions/retrieve-domain-feed/run', {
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
| `date` | string | no | Filter feed items reported on or after this date in Y-m-d format. |
| `id` | string | yes | The ULID of the domain. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "domain": {
        "id": "string",
        "value": "string"
      },
      "mailStream": "string",
      "message": "string",
      "reportedAt": "string",
      "seedMessage": {
        "subject": "string"
      },
      "spfDomain": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `domain.id` | string | Related domain ULID. |
| `domain.value` | string | Related domain value. |
| `mailStream` | string | Mail stream name. |
| `message` | string | Feed message when present. |
| `reportedAt` | string | Feed event timestamp. |
| `seedMessage.subject` | string | Seed message subject when present. |
| `spfDomain` | string | SPF domain value when present. |

## Native endpoint

Through the native Postmaster+ API, this operation is `GET /api/v1/domains/:id/feed` (base URL `https://postmasterplus.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-domain-feed.md) for the provider-specific parameters and requirements.

