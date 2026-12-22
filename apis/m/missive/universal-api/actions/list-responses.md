# Missive: List Responses

Retrieves responses from your Missive workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/missive/actions/list-responses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Missive `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/missive/actions/list-responses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/missive/actions/list-responses/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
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
| `organization` | string | no | Organization ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "responses": [
        {
          "body": "string",
          "externalId": {},
          "externalSource": {},
          "id": "string",
          "modifiedAt": 1,
          "organization": "string",
          "sharedLabels": {},
          "shareWithTeam": {},
          "subject": {},
          "title": "string",
          "user": {}
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `responses[].body` | string |  |
| `responses[].externalId` | object |  |
| `responses[].externalSource` | object |  |
| `responses[].id` | string |  |
| `responses[].modifiedAt` | number |  |
| `responses[].organization` | string |  |
| `responses[].sharedLabels` | object |  |
| `responses[].shareWithTeam` | object |  |
| `responses[].subject` | object |  |
| `responses[].title` | string |  |
| `responses[].user` | object |  |

## Native endpoint

Through the native Missive API, this operation is `GET /responses` (base URL `https://public.missiveapp.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-responses.md) for the provider-specific parameters and requirements.

