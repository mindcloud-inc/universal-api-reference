# <img src="https://images.mindcloud.co/apps/icons/updownio_1773864050089.png" alt="updown.io logo" width="28" height="28"> updown.io: Universal API

Monitor websites, manage checks, alert recipients, monitoring nodes, and status pages in updown.io.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/updownio/latest
- **Category:** IT Operations / Observability
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://updown.io
- **Vendor API docs:** https://updown.io/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Checks](actions/list-checks.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/updownio/actions/list-checks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (18)

### Check

| Action | Operation | Description |
| --- | --- | --- |
| [Create Check](actions/create-check.md) | create | Creates a new check in updown.io. |
| [Delete Check](actions/delete-check.md) | delete | Deletes an existing check from updown.io. |
| [Get Check](actions/get-check.md) | read | Retrieves a monitoring check from updown.io. |
| [List Checks](actions/list-checks.md) | read | Retrieves all monitoring checks from updown.io. |
| [Update Check](actions/update-check.md) | update | Updates an existing check in updown.io. |

### Check Downtime

| Action | Operation | Description |
| --- | --- | --- |
| [List Check Downtimes](actions/list-check-downtimes.md) | read | Retrieves all check downtimes from updown.io. |

### Check Metric

| Action | Operation | Description |
| --- | --- | --- |
| [Get Check Metrics](actions/get-check-metrics.md) | read | Retrieves detailed check metrics from updown.io. |

### Node

| Action | Operation | Description |
| --- | --- | --- |
| [List Nodes](actions/list-nodes.md) | read | Retrieves all monitoring nodes from updown.io. |

### Node Ip Address

| Action | Operation | Description |
| --- | --- | --- |
| [List Node IP Addresses](actions/list-node-ip-addresses.md) | read | Retrieves node IP addresses from updown.io. |

### Node Ipv4 Address

| Action | Operation | Description |
| --- | --- | --- |
| [List Node IPv4 Addresses](actions/list-node-ipv4-addresses.md) | read | Retrieves node IPv4 addresses from updown.io. |

### Node Ipv6 Address

| Action | Operation | Description |
| --- | --- | --- |
| [List Node IPv6 Addresses](actions/list-node-ipv6-addresses.md) | read | Retrieves node IPv6 addresses from updown.io. |

### Recipient

| Action | Operation | Description |
| --- | --- | --- |
| [Create Recipient](actions/create-recipient.md) | create | Creates a new alert recipient in updown.io. |
| [Delete Recipient](actions/delete-recipient.md) | delete | Deletes an alert recipient from updown.io. |
| [List Recipients](actions/list-recipients.md) | read | Retrieves all alert recipients from updown.io. |

### Status Page

| Action | Operation | Description |
| --- | --- | --- |
| [Create Status Page](actions/create-status-page.md) | create | Creates a new status page in updown.io. |
| [Delete Status Page](actions/delete-status-page.md) | delete | Deletes an existing status page from updown.io. |
| [List Status Pages](actions/list-status-pages.md) | read | Retrieves all status pages from updown.io. |
| [Update Status Page](actions/update-status-page.md) | update | Updates an existing status page in updown.io. |

