# Universe: List Email Templates

Retrieves the email templates from Universe.

```
POST https://connect.mindcloud.co/v2/universal/apps/universe/actions/list-email-templates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Universe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/universe/actions/list-email-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "query ListEmailTemplates($eventId: ID!) {\n  emailTemplates(listingId: $eventId) {\n    id\n    name\n    subject\n    isDefault\n    updatedAt\n    title {\n      id\n      text\n      color\n      backgroundColor\n    }\n  }\n}"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/universe/actions/list-email-templates/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "query ListEmailTemplates($eventId: ID!) {\n  emailTemplates(listingId: $eventId) {\n    id\n    name\n    subject\n    isDefault\n    updatedAt\n    title {\n      id\n      text\n      color\n      backgroundColor\n    }\n  }\n}"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Universe GraphQL query document to execute for this action. Default: `query ListEmailTemplates($eventId: ID!) {\n  emailTemplates(listingId: $eventId) {\n    id\n    name\n    subject\n    isDefault\n    updatedAt\n    title {\n      id\n      text\n      color\n      backgroundColor\n    }\n  }\n}`. |
| `variables` | object | no | Optional GraphQL variables object for the email templates query. Default: `{"eventId":"69bc5bb99abe4b003ceea74f"}`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Universe API returns.

## Native endpoint

Through the native Universe API, this operation is `POST /graphql` (base URL `https://www.universe.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-email-templates.md) for the provider-specific parameters and requirements.

