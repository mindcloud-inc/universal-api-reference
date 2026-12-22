# <img src="https://images.mindcloud.co/apps/icons/planyo_1774033214184.png" alt="Planyo logo" width="28" height="28"> Planyo: Universal API

Manage Planyo reservations, resources, users, and payments

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/planyo/latest
- **Category:** Productivity / Scheduling
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.planyo.com
- **Vendor API docs:** https://www.planyo.com/api.php

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Site Info](actions/get-site-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/planyo/actions/get-site-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Event Time

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event Times](actions/get-event-times.md) | read | Retrieves event times from Planyo. |

### Payment

| Action | Operation | Description |
| --- | --- | --- |
| [List Payments](actions/list-payments.md) | read | Retrieves payments from Planyo. |

### Rental Price

| Action | Operation | Description |
| --- | --- | --- |
| [Get Rental Price](actions/get-rental-price.md) | read | Retrieves a rental price from Planyo. |

### Reservation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Reservation](actions/create-reservation.md) | create | Creates a new reservation in Planyo. |
| [Delete Reservation](actions/delete-reservation.md) | delete | Deletes an existing reservation from Planyo. |
| [Do Reservation Action](actions/do-reservation-action.md) | update | Performs a reservation action in Planyo. |
| [Get Reservation Data](actions/get-reservation-data.md) | read | Retrieves reservation data from Planyo. |
| [List Reservations](actions/list-reservations.md) | read | Retrieves reservations from Planyo. |
| [Update Reservation](actions/update-reservation.md) | update | Updates an existing reservation in Planyo. |

### Reservation Check

| Action | Operation | Description |
| --- | --- | --- |
| [Can Make Reservation](actions/can-make-reservation.md) | read | Checks whether a reservation can be made in Planyo. |

### Reservation Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Reservation Actions](actions/get-reservation-actions.md) | read | Retrieves reservation actions from Planyo. |

### Reservation Payment

| Action | Operation | Description |
| --- | --- | --- |
| [Add Reservation Payment](actions/add-reservation-payment.md) | create | Adds a reservation payment in Planyo. |
| [List Reservation Payments](actions/list-reservation-payments.md) | read | Retrieves reservation payments from Planyo. |
| [Remove Reservation Payment](actions/remove-reservation-payment.md) | delete | Deletes a reservation payment from Planyo. |
| [Update Reservation Payment](actions/update-reservation-payment.md) | update | Updates a reservation payment in Planyo. |

### Reservation Payment Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Get Reservation Payment Amount](actions/get-reservation-payment-amount.md) | read | Retrieves a reservation payment amount from Planyo. |

### Reservation Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Reservations](actions/search-reservations.md) | read | Finds reservations in Planyo by query. |

### Resource

| Action | Operation | Description |
| --- | --- | --- |
| [Get Resource Info](actions/get-resource-info.md) | read | Retrieves resource information from Planyo. |
| [List Resources](actions/list-resources.md) | read | Retrieves resources from Planyo. |

### Site

| Action | Operation | Description |
| --- | --- | --- |
| [Get Site Info](actions/get-site-info.md) | read | Retrieves site information from Planyo. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Add User](actions/add-user.md) | create | Creates a new user in Planyo. |
| [Get User Data](actions/get-user-data.md) | read | Retrieves user data from Planyo. |
| [List Users](actions/list-users.md) | read | Retrieves users from Planyo. |
| [Update User](actions/update-user.md) | update | Updates an existing user in Planyo. |

