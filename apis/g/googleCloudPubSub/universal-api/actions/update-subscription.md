# Google Cloud Pub/Sub: Update Subscription

Updates a subscription in Google Cloud Pub/Sub.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleCloudPubSub/actions/update-subscription/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Cloud Pub/Sub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleCloudPubSub/actions/update-subscription/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleCloudPubSub/actions/update-subscription/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | Required. Identifier. The name of the subscription. It must have the format `projects/{project}/subscriptions/{subscription}`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ackDeadlineSeconds": 1,
      "analyticsHubSubscriptionInfo": {
        "listing": "string",
        "subscription": "string"
      },
      "bigqueryConfig": {
        "dropUnknownFields": true,
        "serviceAccountEmail": "ava@example.com",
        "state": "string",
        "table": "string",
        "useTableSchema": true,
        "useTopicSchema": true,
        "writeMetadata": true
      },
      "bigtableConfig": {
        "appProfileId": "string",
        "serviceAccountEmail": "ava@example.com",
        "state": "string",
        "table": "string",
        "writeMetadata": true
      },
      "cloudStorageConfig": {
        "avroConfig": {
          "useTopicSchema": true,
          "writeMetadata": true
        },
        "bucket": "string",
        "filenameDatetimeFormat": "Ava Chen",
        "filenamePrefix": "Ava Chen",
        "filenameSuffix": "Ava Chen",
        "maxBytes": "string",
        "maxDuration": "string",
        "maxMessages": "string",
        "serviceAccountEmail": "ava@example.com",
        "state": "string"
      },
      "deadLetterPolicy": {
        "deadLetterTopic": "string",
        "maxDeliveryAttempts": 1
      },
      "detached": true,
      "enableExactlyOnceDelivery": true,
      "enableMessageOrdering": true,
      "expirationPolicy": {
        "ttl": "string"
      },
      "filter": "string",
      "messageRetentionDuration": "string",
      "messageTransforms": [
        {
          "aiInference": {
            "endpoint": "string",
            "serviceAccountEmail": "ava@example.com"
          },
          "disabled": true,
          "enabled": true,
          "javascriptUdf": {
            "code": "string",
            "functionName": "Ava Chen"
          }
        }
      ],
      "name": "Ava Chen",
      "pushConfig": {
        "noWrapper": {
          "writeMetadata": true
        },
        "oidcToken": {
          "audience": "string",
          "serviceAccountEmail": "ava@example.com"
        },
        "pushEndpoint": "string"
      },
      "retainAckedMessages": true,
      "retryPolicy": {
        "maximumBackoff": "string",
        "minimumBackoff": "string"
      },
      "state": "string",
      "topic": "string",
      "topicMessageRetentionDuration": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ackDeadlineSeconds` | number |  |
| `analyticsHubSubscriptionInfo.listing` | string |  |
| `analyticsHubSubscriptionInfo.subscription` | string |  |
| `bigqueryConfig.dropUnknownFields` | boolean |  |
| `bigqueryConfig.serviceAccountEmail` | string |  |
| `bigqueryConfig.state` | string |  |
| `bigqueryConfig.table` | string |  |
| `bigqueryConfig.useTableSchema` | boolean |  |
| `bigqueryConfig.useTopicSchema` | boolean |  |
| `bigqueryConfig.writeMetadata` | boolean |  |
| `bigtableConfig.appProfileId` | string |  |
| `bigtableConfig.serviceAccountEmail` | string |  |
| `bigtableConfig.state` | string |  |
| `bigtableConfig.table` | string |  |
| `bigtableConfig.writeMetadata` | boolean |  |
| `cloudStorageConfig.avroConfig.useTopicSchema` | boolean |  |
| `cloudStorageConfig.avroConfig.writeMetadata` | boolean |  |
| `cloudStorageConfig.bucket` | string |  |
| `cloudStorageConfig.filenameDatetimeFormat` | string |  |
| `cloudStorageConfig.filenamePrefix` | string |  |
| `cloudStorageConfig.filenameSuffix` | string |  |
| `cloudStorageConfig.maxBytes` | string |  |
| `cloudStorageConfig.maxDuration` | string |  |
| `cloudStorageConfig.maxMessages` | string |  |
| `cloudStorageConfig.serviceAccountEmail` | string |  |
| `cloudStorageConfig.state` | string |  |
| `deadLetterPolicy.deadLetterTopic` | string |  |
| `deadLetterPolicy.maxDeliveryAttempts` | number |  |
| `detached` | boolean |  |
| `enableExactlyOnceDelivery` | boolean |  |
| `enableMessageOrdering` | boolean |  |
| `expirationPolicy.ttl` | string |  |
| `filter` | string |  |
| `messageRetentionDuration` | string |  |
| `messageTransforms[].aiInference.endpoint` | string |  |
| `messageTransforms[].aiInference.serviceAccountEmail` | string |  |
| `messageTransforms[].disabled` | boolean |  |
| `messageTransforms[].enabled` | boolean |  |
| `messageTransforms[].javascriptUdf.code` | string |  |
| `messageTransforms[].javascriptUdf.functionName` | string |  |
| `name` | string |  |
| `pushConfig.noWrapper.writeMetadata` | boolean |  |
| `pushConfig.oidcToken.audience` | string |  |
| `pushConfig.oidcToken.serviceAccountEmail` | string |  |
| `pushConfig.pushEndpoint` | string |  |
| `retainAckedMessages` | boolean |  |
| `retryPolicy.maximumBackoff` | string |  |
| `retryPolicy.minimumBackoff` | string |  |
| `state` | string |  |
| `topic` | string |  |
| `topicMessageRetentionDuration` | string |  |

## Native endpoint

Through the native Google Cloud Pub/Sub API, this operation is `PATCH /v1/:name` (base URL `https://pubsub.googleapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-subscription.md) for the provider-specific parameters and requirements.

