# <img src="https://images.mindcloud.co/apps/icons/key-vox_1775066342478.png" alt="KeyVox logo" width="28" height="28"> KeyVox: Universal API

KeyVox provides smart lock, locker, access, and reservation APIs for hospitality and property operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/keyVox/latest
- **Category:** IT Operations / Security & Identity
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://keyvox.co
- **Vendor API docs:** https://developers.keyvox.co/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Units](actions/list-units.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/keyVox/actions/list-units/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Access Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Create Lock Card](actions/create-lock-card.md) | create | Creates a new lock card in KeyVox. |
| [Create Lock PIN](actions/create-lock-pin.md) | create | Creates a new lock PIN in KeyVox. |
| [Create Locker PIN](actions/create-locker-pin.md) | create | Creates a new locker PIN in KeyVox. |
| [Delete Lock Card](actions/delete-lock-card.md) | delete | Deletes an existing lock card from KeyVox. |
| [Delete Lock PIN](actions/delete-lock-pin.md) | delete | Deletes an existing lock PIN from KeyVox. |
| [Delete Locker PIN](actions/delete-locker-pin.md) | delete | Deletes an existing locker PIN from KeyVox. |
| [Get Lock Card Status](actions/get-lock-card-status.md) | read | Retrieves a lock card status from KeyVox. |
| [Get Lock PIN Status](actions/get-lock-pin-status.md) | read | Retrieves a lock PIN status from KeyVox. |
| [Issue Lock Key](actions/issue-lock-key.md) | create | Issues a lock key for a KeyVox user. |
| [List Lock Cards](actions/list-lock-cards.md) | read | Lists lock cards in your KeyVox account. |
| [List Lock PINs](actions/list-lock-pi-ns.md) | read | Lists lock PINs in your KeyVox account. |
| [List Unit PINs](actions/list-unit-pi-ns.md) | read | Lists unit PINs in your KeyVox account. |
| [Update Lock Card](actions/update-lock-card.md) | update | Updates an existing lock card in KeyVox. |
| [Update Lock PIN](actions/update-lock-pin.md) | update | Updates an existing lock PIN in KeyVox. |
| [Update Locker PIN](actions/update-locker-pin.md) | update | Updates an existing locker PIN in KeyVox. |

### Devices

| Action | Operation | Description |
| --- | --- | --- |
| [Get Lock Status](actions/get-lock-status.md) | read | Retrieves a lock status from KeyVox. |
| [Get Locker Status](actions/get-locker-status.md) | read | Retrieves a locker status from KeyVox. |
| [List Lock Events](actions/list-lock-events.md) | read | Lists lock events in your KeyVox account. |
| [List Lock History](actions/list-lock-history.md) | read | Lists lock history in your KeyVox account. |
| [List Lockers](actions/list-lockers.md) | read | Lists lockers in your KeyVox account. |
| [List Locks](actions/list-locks.md) | read | Lists locks in your KeyVox account. |
| [Set Lock State](actions/set-lock-state.md) | update | Sets a lock to locked or unlocked in KeyVox. |
| [Unlock Locker](actions/unlock-locker.md) | update | Unlocks an existing locker in KeyVox. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Place Details](actions/get-place-details.md) | read | Retrieves place details from your KeyVox account. |
| [List Available Places](actions/list-available-places.md) | read | Lists available places in your KeyVox account. |
| [List Places](actions/list-places.md) | read | Lists places in your KeyVox account. |
| [List Reservable Units](actions/list-reservable-units.md) | read | Lists doors in your KeyVox account. |
| [List Units](actions/list-units.md) | read | Lists rooms and devices in your KeyVox account. |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Booking](actions/cancel-booking.md) | delete | Cancels an existing booking in KeyVox. |
| [Check In Booking](actions/check-in-booking.md) | update | Checks a booking in to KeyVox. |
| [Check Out Booking](actions/check-out-booking.md) | update | Checks a booking out from KeyVox. |
| [Create Booking](actions/create-booking.md) | create | Creates a new booking in KeyVox. |
| [Get Booking Details](actions/get-booking-details.md) | read | Retrieves booking details from your KeyVox account. |
| [List Booking Orders](actions/list-booking-orders.md) | read | Lists booking orders in your KeyVox account. |
| [List Bookings](actions/list-bookings.md) | read | Lists bookings in your KeyVox account. |
| [Update Booking](actions/update-booking.md) | update | Updates an existing booking in KeyVox. |

### Schedules

| Action | Operation | Description |
| --- | --- | --- |
| [Get Plan Details](actions/get-plan-details.md) | read | Retrieves room plan details from KeyVox. |
| [List Plans](actions/list-plans.md) | read | Lists room plans in your KeyVox account. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a new user in KeyVox. |
| [Update User](actions/update-user.md) | update | Updates an existing user in KeyVox. |

