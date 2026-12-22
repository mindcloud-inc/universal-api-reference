# <img src="https://images.mindcloud.co/apps/icons/universe_1773952464739.png" alt="Universe logo" width="28" height="28"> Universe: Universal API

Universe GraphQL integration for hosts, events, attendees, orders, discount codes, access keys, rates, categories, countries, and check-in workflows. The app includes 34 actions with live-validated QA coverage plus clearly documented in-development endpoints that still require account permissions or fixture data.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/universe/latest
- **Category:** Marketing / Events & Webinars
- **Actions:** 34
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.universe.com/
- **Vendor API docs:** https://developers.universe.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Viewer](actions/get-viewer.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/universe/actions/get-viewer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "query { viewer { id firstName lastName memberships { nodes { id owner { id name } } } } }"
  }
}'
```

## Actions (34)

### Accesstoken

| Action | Operation | Description |
| --- | --- | --- |
| [List Event Access Keys](actions/list-event-access-keys.md) | read | Retrieves access keys for a specific Universe event. |

### Address

| Action | Operation | Description |
| --- | --- | --- |
| [List Stripe Countries](actions/list-stripe-countries.md) | read | Retrieves available Stripe countries from Universe. |
| [List Whitelisted Countries](actions/list-whitelisted-countries.md) | read | Retrieves the whitelisted countries from Universe. |

### Attendee

| Action | Operation | Description |
| --- | --- | --- |
| [List Event Attendees](actions/list-event-attendees.md) | read | Retrieves attendees for a specific Universe event. |
| [List Host Attendees](actions/list-host-attendees.md) | read | Retrieves attendees for a specified Universe host. |

### Calendar

| Action | Operation | Description |
| --- | --- | --- |
| [List Calendar Widgets](actions/list-calendar-widgets.md) | read | Retrieves calendar widgets for a Universe host. |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Categories](actions/list-categories.md) | read | Retrieves the available categories from Universe. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Get Host](actions/get-host.md) | read | Retrieves a specific host from Universe. |

### Discount

| Action | Operation | Description |
| --- | --- | --- |
| [Get Discount](actions/get-discount.md) | read | Retrieves a specific discount from Universe. |
| [List Event Discount Codes](actions/list-event-discount-codes.md) | read | Retrieves discount codes for a specific Universe event. |
| [Upsert Event Discounts](actions/upsert-event-discounts.md) | update | Creates or updates discounts for a Universe event. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event](actions/get-event.md) | read | Retrieves a specific event from Universe. |
| [List Events](actions/list-events.md) | read | Retrieves events for a specified Universe host. |
| [List Host Events With Tickets](actions/list-host-events-with-tickets.md) | read | Retrieves ticketed events for a specified Universe host. |

### Membership

| Action | Operation | Description |
| --- | --- | --- |
| [Get Membership](actions/get-membership.md) | read | Retrieves a specific membership from Universe. |
| [List Memberships](actions/list-memberships.md) | read | Retrieves memberships for the authenticated viewer in Universe. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order](actions/get-order.md) | read | Retrieves a specific order from Universe. |
| [List Event Orders](actions/list-event-orders.md) | read | Retrieves orders for a specific Universe event. |
| [List Host Orders](actions/list-host-orders.md) | read | Retrieves orders for a specified Universe host. |

### Permission

| Action | Operation | Description |
| --- | --- | --- |
| [List Available Permissions](actions/list-available-permissions.md) | read | Retrieves the available permissions from Universe. |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event Report](actions/get-event-report.md) | read | Retrieves the report preview for a Universe event. |
| [Get Host Report](actions/get-host-report.md) | read | Retrieves the report preview for a Universe host. |

### Screeningquestion

| Action | Operation | Description |
| --- | --- | --- |
| [List Event Questions](actions/list-event-questions.md) | read | Retrieves attendee questions for a specific Universe event. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get Default Email Template](actions/get-default-email-template.md) | read | Retrieves the default email template from Universe. |
| [List Email Templates](actions/list-email-templates.md) | read | Retrieves the email templates from Universe. |

### Ticket

| Action | Operation | Description |
| --- | --- | --- |
| [Check In Order Item](actions/check-in-order-item.md) | update | Checks in a specific Universe order item. |
| [Check Out Order Item](actions/check-out-order-item.md) | update | Checks out a specific Universe order item. |
| [Get Order Item](actions/get-order-item.md) | read | Retrieves a specific order item from Universe. |
| [List Event Rates](actions/list-event-rates.md) | read | Retrieves ticket rates for a specific Universe event. |

### Unknownobject

| Action | Operation | Description |
| --- | --- | --- |
| [List Event Referral Codes](actions/list-event-referral-codes.md) | read | Retrieves referral codes for a specific Universe event. |
| [List Stripe Currencies](actions/list-stripe-currencies.md) | read | Retrieves available Stripe currencies from Universe. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Viewer](actions/get-viewer.md) | read | Retrieves the authenticated viewer from Universe. |
| [List User External Emails](actions/list-user-external-emails.md) | read | Retrieves external email addresses for a Universe user. |

### Userprofile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Profile](actions/get-profile.md) | read | Retrieves a specific profile from Universe. |

