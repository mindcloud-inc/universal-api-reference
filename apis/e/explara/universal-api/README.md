# <img src="https://images.mindcloud.co/apps/icons/explara_1775253299857.png" alt="Explara logo" width="28" height="28"> Explara: Universal API

Explara is an all-in-one platform for creators and small businesses to sell event tickets, memberships, digital products, and raise funds.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/explara/latest
- **Category:** Marketing / Events & Webinars
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.explara.com
- **Vendor API docs:** https://apidocs.explara.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Account Profile](actions/account-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/explara/actions/account-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Attendee

| Action | Operation | Description |
| --- | --- | --- |
| [Attendee Form](actions/attendee-form.md) | read | Retrieves an attendee form from Explara. |
| [List Event Attendees](actions/list-event-attendees.md) | read | Retrieves event attendees from Explara. |

### Cart

| Action | Operation | Description |
| --- | --- | --- |
| [Event Cart Calculation](actions/event-cart-calculation.md) | read | Retrieves an event cart calculation from Explara. |
| [Membership Generate Cart](actions/membership-generate-cart.md) | read | Retrieves a membership cart calculation from Explara. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event Details](actions/get-event-details.md) | read | Retrieves event details from Explara. |
| [List Events](actions/list-events.md) | read | Retrieves events from Explara. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [List Groups](actions/list-groups.md) | read | Retrieves groups from Explara. |

### Member

| Action | Operation | Description |
| --- | --- | --- |
| [Group Members](actions/group-members.md) | read | Retrieves group members from Explara. |
| [Member Profile](actions/member-profile.md) | read | Retrieves a member profile from Explara. |
| [Search Group Members](actions/search-group-members.md) | read | Finds group members in Explara by keyword or email. |

### Membership

| Action | Operation | Description |
| --- | --- | --- |
| [Edit Member Form](actions/edit-member-form.md) | read | Retrieves an edit member form from Explara. |
| [Membership Form](actions/membership-form.md) | read | Retrieves a membership form from Explara. |
| [Membership Members Details](actions/membership-members-details.md) | read | Retrieves membership member details from Explara. |
| [Membership Order Details](actions/membership-order-details.md) | read | Retrieves membership order details from Explara. |
| [My Membership](actions/my-membership.md) | read | Retrieves your memberships from Explara. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Event Generate Order](actions/event-generate-order.md) | create | Creates a new event order in Explara. |
| [Order Details](actions/order-details.md) | read | Retrieves order details from Explara. |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event Report](actions/get-event-report.md) | read | Retrieves an event report from Explara. |

### Ticket

| Action | Operation | Description |
| --- | --- | --- |
| [List Tickets](actions/list-tickets.md) | read | Retrieves tickets from Explara. |

### User Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Account Profile](actions/account-profile.md) | read | Retrieves an account profile from Explara. |

