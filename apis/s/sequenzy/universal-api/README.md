# <img src="https://images.mindcloud.co/apps/icons/sequenzy_1775137598622.png" alt="Sequenzy logo" width="28" height="28"> Sequenzy: Universal API

Sequenzy is an email automation and transactional messaging platform. This app manages subscribers, tags, events, sequences, transactional templates, analytics, and preferences-token generation through the official Sequenzy API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sequenzy/latest
- **Category:** Marketing
- **Actions:** 28
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.sequenzy.com
- **Vendor API docs:** https://docs.sequenzy.com/api-reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Metrics](actions/get-account-metrics.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sequenzy/actions/get-account-metrics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (28)

### Access Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Get Preferences Token](actions/get-preferences-token.md) | create | Creates a preferences token in Sequenzy. |

### Email Templates

| Action | Operation | Description |
| --- | --- | --- |
| [List Transactional Emails](actions/list-transactional-emails.md) | read | Retrieves a list of transactional emails from Sequenzy. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Trigger Event](actions/trigger-event.md) | create | Triggers an event for a subscriber in Sequenzy. |
| [Trigger Events (Bulk)](actions/trigger-events-bulk.md) | create | Triggers events for multiple subscribers in Sequenzy. |

### Metrics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Metrics](actions/get-account-metrics.md) | read | Retrieves account engagement metrics from Sequenzy. |
| [Get Account Metrics (Custom Range)](actions/get-account-metrics-custom-range.md) | read | Retrieves account engagement metrics from Sequenzy for a custom range. |
| [Get Account Metrics (24h)](actions/get-account-metrics24h.md) | read | Retrieves 24-hour account engagement metrics from Sequenzy. |
| [Get Account Metrics (30d)](actions/get-account-metrics30d.md) | read | Retrieves 30-day account engagement metrics from Sequenzy. |
| [Get Recipient Metrics](actions/get-recipient-metrics.md) | read | Retrieves recipient engagement metrics from Sequenzy. |
| [Get Recipient Metrics by Email](actions/get-recipient-metrics-by-email.md) | read | Retrieves recipient engagement metrics from Sequenzy by email. |
| [Get Recipient Metrics by Sequence](actions/get-recipient-metrics-by-sequence.md) | read | Retrieves recipient engagement metrics from Sequenzy for a sequence. |
| [Get Recipient Metrics (30d)](actions/get-recipient-metrics30d.md) | read | Retrieves 30-day recipient engagement metrics from Sequenzy. |

### Subscribers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subscriber](actions/create-subscriber.md) | create | Creates a new subscriber in Sequenzy. |
| [Create Subscriber Without Lists](actions/create-subscriber-without-lists.md) | create | Creates a new subscriber in Sequenzy without assigning lists. |
| [Create Subscriber Without Sequence Enrollment](actions/create-subscriber-without-sequence-enrollment.md) | create | Creates a new subscriber in Sequenzy without sequence enrollment. |
| [Create Unsubscribed Subscriber](actions/create-unsubscribed-subscriber.md) | create | Creates an unsubscribed subscriber in Sequenzy. |
| [Delete Subscriber](actions/delete-subscriber.md) | delete | Deletes an existing subscriber from Sequenzy. |
| [Get Subscriber](actions/get-subscriber.md) | read | Retrieves a subscriber from Sequenzy by email address. |
| [List Subscribers](actions/list-subscribers.md) | read | Retrieves a paginated list of subscribers from Sequenzy. |
| [Merge Subscriber](actions/merge-subscriber.md) | create | Creates or merges a subscriber in Sequenzy by email. |
| [Overwrite Subscriber](actions/overwrite-subscriber.md) | create | Creates or overwrites a subscriber in Sequenzy by email. |
| [Unsubscribe Subscriber](actions/unsubscribe-subscriber.md) | update | Unsubscribes an existing subscriber in Sequenzy. |
| [Update Subscriber](actions/update-subscriber.md) | update | Updates an existing subscriber in Sequenzy. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Add Tag](actions/add-tag.md) | create | Adds a tag to a subscriber in Sequenzy. |
| [Add Tags (Bulk)](actions/add-tags-bulk.md) | create | Adds tags to multiple subscribers in Sequenzy. |

### Workflows

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sequence with AI](actions/create-sequence-with-ai.md) | create | Creates an AI-generated sequence in Sequenzy. |
| [Create Sequence with Steps](actions/create-sequence-with-steps.md) | create | Creates a sequence with explicit steps in Sequenzy. |
| [Get Sequence](actions/get-sequence.md) | read | Retrieves sequence metadata and steps from Sequenzy. |

