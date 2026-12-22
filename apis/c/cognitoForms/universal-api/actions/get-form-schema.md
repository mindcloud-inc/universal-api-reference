# Cognito Forms: Get Form Schema



```
POST https://connect.mindcloud.co/v2/universal/apps/cognitoForms/actions/get-form-schema/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cognito Forms `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cognitoForms/actions/get-form-schema/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "formId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cognitoForms/actions/get-form-schema/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "formId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `formId` | string | yes | The ID of the Form |
| `input` | boolean | no | Determines whether the schema is for incoming requests to the API Default: `false`. |
| `includeLinks` | boolean | no | Determines whether links should be included in the schema Default: `true`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Cognito Forms API returns.

## Native endpoint

Through the native Cognito Forms API, this operation is `GET /forms/:formId/schema` (base URL `https://www.cognitoforms.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-form-schema.md) for the provider-specific parameters and requirements.

