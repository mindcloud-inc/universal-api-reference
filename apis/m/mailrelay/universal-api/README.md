# <img src="https://images.mindcloud.co/apps/icons/mailrelay_1775665894143.png" alt="Mailrelay logo" width="28" height="28"> Mailrelay: Universal API

Mailrelay is an email marketing and transactional email platform for managing subscribers, campaigns, senders, and delivery reporting through a REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mailrelay/latest
- **Category:** Communication / Email Communications
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://mailrelay.com/
- **Vendor API docs:** https://apidocs.mailrelay.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Ping](actions/ping.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailrelay/actions/ping/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Create Campaign](actions/create-campaign.md) | create | Creates a new campaign in Mailrelay. |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves campaign details from your Mailrelay account. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns from your Mailrelay account. |
| [Send Campaign Test](actions/send-campaign-test.md) | create | Sends a Mailrelay campaign to test email addresses. |
| [Update Campaign](actions/update-campaign.md) | update | Updates an existing campaign in Mailrelay. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create | Creates a new subscriber group in Mailrelay. |
| [Get Group](actions/get-group.md) | read | Retrieves subscriber group details from Mailrelay. |
| [List Groups](actions/list-groups.md) | read | Retrieves subscriber groups from your Mailrelay account. |
| [Update Group](actions/update-group.md) | update | Updates an existing subscriber group in Mailrelay. |

### Package

| Action | Operation | Description |
| --- | --- | --- |
| [Get Package Info](actions/get-package-info.md) | read | Retrieves package details from your Mailrelay account. |

### Ping

| Action | Operation | Description |
| --- | --- | --- |
| [Ping](actions/ping.md) | read | Retrieves API connectivity status from Mailrelay. |

### Sender

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sender](actions/create-sender.md) | create | Creates a new sender in Mailrelay. |
| [List Senders](actions/list-senders.md) | read | Retrieves sender profiles from your Mailrelay account. |

### Sent Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sent Campaign](actions/get-sent-campaign.md) | read | Retrieves a sent campaign from Mailrelay. |
| [List Sent Campaigns](actions/list-sent-campaigns.md) | read | Retrieves sent campaigns from your Mailrelay account. |
| [Send Campaign](actions/send-campaign.md) | create | Sends a Mailrelay campaign to its selected audience. |

### Sent Email

| Action | Operation | Description |
| --- | --- | --- |
| [Send Email](actions/send-email.md) | create | Sends an email to one or more recipients through Mailrelay. |

### Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get Stats Summary](actions/get-stats-summary.md) | read | Retrieves account stats summary from Mailrelay. |

### Subscriber

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Update Subscribers](actions/bulk-update-subscribers.md) | update | Updates multiple subscriber records in Mailrelay. |
| [Create Subscriber](actions/create-subscriber.md) | create | Creates a new subscriber in Mailrelay. |
| [Get Subscriber](actions/get-subscriber.md) | read | Retrieves subscriber details from your Mailrelay account. |
| [List Subscribers](actions/list-subscribers.md) | read | Retrieves subscribers from your Mailrelay account. |
| [Sync Subscriber](actions/sync-subscriber.md) | create | Finds a subscriber in Mailrelay, or creates one if no match is found. |
| [Update Subscriber](actions/update-subscriber.md) | update | Updates an existing subscriber in Mailrelay. |

