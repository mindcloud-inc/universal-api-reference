# <img src="https://images.mindcloud.co/apps/icons/google-cloud-pub-sub_1776962753808.png" alt="Google Cloud Pub/Sub logo" width="28" height="28"> Google Cloud Pub/Sub: Universal API

Publish, subscribe, and manage Pub/Sub topics, subscriptions, and schemas

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/googleCloudPubSub/latest
- **Category:** IT Operations / Integration & Automation
- **Actions:** 46
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://cloud.google.com/pubsub
- **Vendor API docs:** https://docs.cloud.google.com/pubsub/docs/reference/rest

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Topics](actions/list-topics.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleCloudPubSub/actions/list-topics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "project": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Actions (46)

### Schema

| Action | Operation | Description |
| --- | --- | --- |
| [Commit Schema Revision](actions/commit-schema-revision.md) | update | Commits a new schema revision in Google Cloud Pub/Sub. |
| [Create Schema](actions/create-schema.md) | create | Creates a schema in Google Cloud Pub/Sub. |
| [Delete Schema](actions/delete-schema.md) | delete | Deletes a schema from Google Cloud Pub/Sub. |
| [Delete Schema Revision](actions/delete-schema-revision.md) | delete | Deletes a schema revision from Google Cloud Pub/Sub. |
| [Get Schema](actions/get-schema.md) | read | Retrieves a schema from Google Cloud Pub/Sub. |
| [Get Schema IAM Policy](actions/get-schema-iam-policy.md) | read | Retrieves a schema IAM policy from Google Cloud Pub/Sub. |
| [List Schema Revisions](actions/list-schema-revisions.md) | read | Retrieves schema revisions from Google Cloud Pub/Sub. |
| [List Schemas](actions/list-schemas.md) | read | Retrieves schemas from Google Cloud Pub/Sub. |
| [Roll Back Schema Revision](actions/roll-back-schema-revision.md) | update | Rolls back a schema revision in Google Cloud Pub/Sub. |
| [Set Schema IAM Policy](actions/set-schema-iam-policy.md) | update | Sets a schema IAM policy in Google Cloud Pub/Sub. |
| [Test Schema IAM Permissions](actions/test-schema-iam-permissions.md) | read | Tests schema IAM permissions in Google Cloud Pub/Sub. |
| [Validate Message Against Schema](actions/validate-message-against-schema.md) | read | Validates a message against a schema in Google Cloud Pub/Sub. |
| [Validate Schema](actions/validate-schema.md) | read | Validates a schema in Google Cloud Pub/Sub. |

### Snapshot

| Action | Operation | Description |
| --- | --- | --- |
| [Create Snapshot](actions/create-snapshot.md) | create | Creates a snapshot in Google Cloud Pub/Sub. |
| [Delete Snapshot](actions/delete-snapshot.md) | delete | Deletes a snapshot from Google Cloud Pub/Sub. |
| [Get Snapshot](actions/get-snapshot.md) | read | Retrieves a snapshot from Google Cloud Pub/Sub. |
| [Get Snapshot IAM Policy](actions/get-snapshot-iam-policy.md) | read | Retrieves a snapshot IAM policy from Google Cloud Pub/Sub. |
| [List Snapshots](actions/list-snapshots.md) | read | Retrieves snapshots from Google Cloud Pub/Sub. |
| [List Topic Snapshots](actions/list-topic-snapshots.md) | read | Retrieves snapshots for a topic in Google Cloud Pub/Sub. |
| [Set Snapshot IAM Policy](actions/set-snapshot-iam-policy.md) | update | Sets a snapshot IAM policy in Google Cloud Pub/Sub. |
| [Test Snapshot IAM Permissions](actions/test-snapshot-iam-permissions.md) | read | Tests snapshot IAM permissions in Google Cloud Pub/Sub. |
| [Update Snapshot](actions/update-snapshot.md) | update | Updates a snapshot in Google Cloud Pub/Sub. |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Acknowledge Messages](actions/acknowledge-messages.md) | update | Acknowledges subscription messages in Google Cloud Pub/Sub. |
| [Create Subscription](actions/create-subscription.md) | create | Creates a subscription in Google Cloud Pub/Sub. |
| [Delete Subscription](actions/delete-subscription.md) | delete | Deletes a subscription from Google Cloud Pub/Sub. |
| [Detach Subscription](actions/detach-subscription.md) | update | Detaches a subscription from its topic in Google Cloud Pub/Sub. |
| [Get Subscription](actions/get-subscription.md) | read | Retrieves a subscription from Google Cloud Pub/Sub. |
| [Get Subscription IAM Policy](actions/get-subscription-iam-policy.md) | read | Retrieves a subscription IAM policy from Google Cloud Pub/Sub. |
| [List Subscriptions](actions/list-subscriptions.md) | read | Retrieves subscriptions from Google Cloud Pub/Sub. |
| [List Topic Subscriptions](actions/list-topic-subscriptions.md) | read | Retrieves subscriptions for a topic in Google Cloud Pub/Sub. |
| [Modify Ack Deadline](actions/modify-ack-deadline.md) | update | Modifies a subscription ack deadline in Google Cloud Pub/Sub. |
| [Modify Push Config](actions/modify-push-config.md) | update | Modifies a subscription push config in Google Cloud Pub/Sub. |
| [Pull Messages](actions/pull-messages.md) | read | Pulls messages from Google Cloud Pub/Sub. |
| [Seek Subscription](actions/seek-subscription.md) | update | Seeks a subscription to a timestamp or snapshot in Google Cloud Pub/Sub. |
| [Set Subscription IAM Policy](actions/set-subscription-iam-policy.md) | update | Sets a subscription IAM policy in Google Cloud Pub/Sub. |
| [Test Subscription IAM Permissions](actions/test-subscription-iam-permissions.md) | read | Tests subscription IAM permissions in Google Cloud Pub/Sub. |
| [Update Subscription](actions/update-subscription.md) | update | Updates a subscription in Google Cloud Pub/Sub. |

### Topic

| Action | Operation | Description |
| --- | --- | --- |
| [Create Topic](actions/create-topic.md) | create | Creates a topic in Google Cloud Pub/Sub. |
| [Delete Topic](actions/delete-topic.md) | delete | Deletes a topic from Google Cloud Pub/Sub. |
| [Get Topic](actions/get-topic.md) | read | Retrieves a topic from Google Cloud Pub/Sub. |
| [Get Topic IAM Policy](actions/get-topic-iam-policy.md) | read | Retrieves a topic IAM policy from Google Cloud Pub/Sub. |
| [List Topics](actions/list-topics.md) | read | Retrieves topics from Google Cloud Pub/Sub. |
| [Publish Messages](actions/publish-messages.md) | create | Publishes messages to a topic in Google Cloud Pub/Sub. |
| [Set Topic IAM Policy](actions/set-topic-iam-policy.md) | update | Sets a topic IAM policy in Google Cloud Pub/Sub. |
| [Test Topic IAM Permissions](actions/test-topic-iam-permissions.md) | read | Tests topic IAM permissions in Google Cloud Pub/Sub. |
| [Update Topic](actions/update-topic.md) | update | Updates a topic in Google Cloud Pub/Sub. |

