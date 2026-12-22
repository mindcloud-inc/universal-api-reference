# Google Cloud Pub/Sub: Get Subscription IAM Policy

Retrieves a subscription IAM policy from Google Cloud Pub/Sub.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleCloudPubSub/actions/get-subscription-iam-policy/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Cloud Pub/Sub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleCloudPubSub/actions/get-subscription-iam-policy/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "resource": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleCloudPubSub/actions/get-subscription-iam-policy/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "resource": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `resource` | string | yes | REQUIRED: The resource for which the policy is being requested. See [Resource names](https://cloud.google.com/apis/design/resource_names) for the appropriate value for this field. |
| `optionsRequestedPolicyVersion` | number | no | Optional. The maximum policy version that will be used to format the policy. Valid values are 0, 1, and 3. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bindings": [
        {
          "condition": {
            "description": "string",
            "expression": "string",
            "location": "string",
            "title": "string"
          },
          "members": [
            [
              "string"
            ]
          ],
          "role": "string"
        }
      ],
      "etag": "string",
      "version": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bindings[].condition.description` | string |  |
| `bindings[].condition.expression` | string |  |
| `bindings[].condition.location` | string |  |
| `bindings[].condition.title` | string |  |
| `bindings[].members[]` | array<string> |  |
| `bindings[].role` | string |  |
| `etag` | string |  |
| `version` | number |  |

## Native endpoint

Through the native Google Cloud Pub/Sub API, this operation is `GET /v1/:resource:getIamPolicy` (base URL `https://pubsub.googleapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-subscription-iam-policy.md) for the provider-specific parameters and requirements.

