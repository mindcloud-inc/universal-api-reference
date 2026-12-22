# <img src="https://images.mindcloud.co/apps/icons/camping-care_1775759956367.png" alt="Starfish logo" width="28" height="28"> Starfish: Universal API

Manage reservations, guests, accommodations, invoices, and payments

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/starfish/latest
- **Category:** Support / Field Service
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.camping.care
- **Vendor API docs:** https://developer.camping.care/docs/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/starfish/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (23)

### Accommodation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Accommodation](actions/create-accommodation.md) | create | Creates a new accommodation in Starfish. |
| [Delete Accommodation](actions/delete-accommodation.md) | delete | Deletes an existing accommodation from Starfish. |
| [Get Accommodation](actions/get-accommodation.md) | read | Retrieves a specific accommodation from Starfish. |
| [List Accommodations](actions/list-accommodations.md) | read | Retrieves a list of accommodations from Starfish. |
| [Update Accommodation](actions/update-accommodation.md) | update | Updates an existing accommodation in Starfish. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Starfish. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from Starfish. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a specific contact from Starfish. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves a list of contacts from Starfish. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Starfish. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice](actions/create-invoice.md) | create | Creates a new invoice in Starfish. |
| [Delete Invoice](actions/delete-invoice.md) | delete | Deletes an existing invoice from Starfish. |
| [Get Invoice](actions/get-invoice.md) | read | Retrieves a specific invoice from Starfish. |
| [List Invoices](actions/list-invoices.md) | read | Retrieves a list of invoices from Starfish. |
| [Update Invoice](actions/update-invoice.md) | update | Updates an existing invoice in Starfish. |

### Place

| Action | Operation | Description |
| --- | --- | --- |
| [Create Place](actions/create-place.md) | create | Creates a new place in a Starfish accommodation. |
| [Get Place](actions/get-place.md) | read | Retrieves a specific place from a Starfish accommodation. |
| [List Places](actions/list-places.md) | read | Retrieves places for a specific accommodation in Starfish. |
| [Update Place](actions/update-place.md) | update | Updates an existing place in a Starfish accommodation. |

### Reservation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Reservation](actions/create-reservation.md) | create | Creates a new reservation in Starfish. |
| [Get Reservation](actions/get-reservation.md) | read | Retrieves a specific reservation from Starfish. |
| [List Reservations](actions/list-reservations.md) | read | Retrieves a list of reservations from Starfish. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current authenticated user from Starfish. |

