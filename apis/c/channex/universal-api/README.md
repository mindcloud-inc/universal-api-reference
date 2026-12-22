# <img src="https://images.mindcloud.co/apps/icons/images_1775068378991.jpeg" alt="Channex logo" width="28" height="28"> Channex: Universal API

Manage properties, inventory, rates, bookings, and channel updates

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/channex/latest
- **Category:** Commerce / ERP
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://channex.io
- **Vendor API docs:** https://docs.channex.io/api-v.1-documentation/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Properties](actions/list-properties.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/channex/actions/list-properties/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (40)

### Availability

| Action | Operation | Description |
| --- | --- | --- |
| [Get Availability](actions/get-availability.md) | read | Retrieves room type availability from Channex. |
| [Update Availability](actions/update-availability.md) | update | Updates room type availability in Channex. |

### Booking

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Booking Due Invalid Card](actions/cancel-booking-due-invalid-card.md) | update | Cancels a booking for an invalid card in Channex. |
| [Get Booking](actions/get-booking.md) | read | Retrieves an existing booking from Channex. |
| [List Bookings](actions/list-bookings.md) | read | Retrieves bookings from your Channex account. |
| [Report Booking Invalid Card](actions/report-booking-invalid-card.md) | update | Reports an invalid booking card in Channex. |
| [Report Booking No Show](actions/report-booking-no-show.md) | update | Reports a booking no-show in Channex. |

### Booking Revision

| Action | Operation | Description |
| --- | --- | --- |
| [Acknowledge Booking Revision](actions/acknowledge-booking-revision.md) | update | Acknowledges a booking revision in Channex. |
| [Get Booking Revision](actions/get-booking-revision.md) | read | Retrieves a booking revision from Channex. |
| [Get Booking Revision Feed](actions/get-booking-revision-feed.md) | read | Retrieves the booking revision feed from Channex. |
| [List Booking Revisions](actions/list-booking-revisions.md) | read | Retrieves booking revisions from your Channex account. |

### Channel Availability Rule

| Action | Operation | Description |
| --- | --- | --- |
| [Create Channel Availability Rule](actions/create-channel-availability-rule.md) | create | Creates a channel availability rule in Channex. |
| [Delete Channel Availability Rule](actions/delete-channel-availability-rule.md) | delete | Deletes a channel availability rule from Channex. |
| [Get Channel Availability Rule](actions/get-channel-availability-rule.md) | read | Retrieves a channel availability rule from Channex. |
| [List Channel Availability Rules](actions/list-channel-availability-rules.md) | read | Retrieves channel availability rules from Channex. |
| [Update Channel Availability Rule](actions/update-channel-availability-rule.md) | update | Updates a channel availability rule in Channex. |

### Property

| Action | Operation | Description |
| --- | --- | --- |
| [Create Property](actions/create-property.md) | create | Creates a new property in Channex. |
| [Get Property](actions/get-property.md) | read | Retrieves an existing property from Channex. |
| [List Properties](actions/list-properties.md) | read | Retrieves properties from your Channex account. |
| [List Property Options](actions/list-property-options.md) | read | Retrieves property options from your Channex account. |
| [Update Property](actions/update-property.md) | update | Updates an existing property in Channex. |

### Rate Plan

| Action | Operation | Description |
| --- | --- | --- |
| [Create Rate Plan](actions/create-rate-plan.md) | create | Creates a rate plan in Channex. |
| [Delete Rate Plan](actions/delete-rate-plan.md) | delete | Deletes a rate plan from Channex. |
| [Get Rate Plan](actions/get-rate-plan.md) | read | Retrieves a rate plan from Channex. |
| [List Rate Plan Options](actions/list-rate-plan-options.md) | read | Retrieves rate plan options from Channex. |
| [List Rate Plans](actions/list-rate-plans.md) | read | Retrieves rate plans from your Channex account. |
| [Update Rate Plan](actions/update-rate-plan.md) | update | Updates a rate plan in Channex. |

### Restriction

| Action | Operation | Description |
| --- | --- | --- |
| [Get Restrictions](actions/get-restrictions.md) | read | Retrieves rate plan restrictions from Channex. |
| [Update Restrictions](actions/update-restrictions.md) | update | Updates rate plan restrictions in Channex. |

### Room Type

| Action | Operation | Description |
| --- | --- | --- |
| [Create Room Type](actions/create-room-type.md) | create | Creates a room type in Channex. |
| [Delete Room Type](actions/delete-room-type.md) | delete | Deletes a room type from Channex. |
| [Get Room Type](actions/get-room-type.md) | read | Retrieves a room type from Channex. |
| [List Room Type Options](actions/list-room-type-options.md) | read | Retrieves room type options from Channex. |
| [List Room Types](actions/list-room-types.md) | read | Retrieves room types from your Channex account. |
| [Update Room Type](actions/update-room-type.md) | update | Updates a room type in Channex. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Channex. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from Channex. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves an existing webhook from Channex. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from your Channex account. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in Channex. |

