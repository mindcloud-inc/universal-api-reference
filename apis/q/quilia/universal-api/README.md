# <img src="https://images.mindcloud.co/apps/icons/favicon-32x32_1774906080242.png" alt="Quilia logo" width="28" height="28"> Quilia: Universal API

Quilia is a HIPAA-compliant client manager for law firms. It helps firms remind clients about appointments, track treatment, collect documents, and sync client activity with case management systems.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/quilia/latest
- **Category:** Productivity / Legal & Contracts
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.quilia.com
- **Vendor API docs:** https://api.quilia.dev/v2

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current API Key Information](actions/get-current-api-key-information.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quilia/actions/get-current-api-key-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (21)

### Api Key Information

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current API Key Information](actions/get-current-api-key-information.md) | read |  |

### Appointments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Appointment](actions/create-appointment.md) | create |  |
| [Delete Appointment](actions/delete-appointment.md) | delete |  |
| [Get Appointment](actions/get-appointment.md) | read |  |
| [Update Appointment](actions/update-appointment.md) | update |  |

### Cases

| Action | Operation | Description |
| --- | --- | --- |
| [Create Case](actions/create-case.md) | create |  |
| [Delete Case](actions/delete-case.md) | delete |  |
| [Get Case](actions/get-case.md) | read |  |
| [List Case Types](actions/list-case-types.md) | read |  |
| [List Cases](actions/list-cases.md) | read |  |
| [Update Case Details](actions/update-case-details.md) | update |  |
| [Update Case Phase](actions/update-case-phase.md) | update |  |

### Client

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client](actions/create-client.md) | create |  |
| [Delete Client](actions/delete-client.md) | delete |  |
| [List Clients](actions/list-clients.md) | read |  |
| [Lookup Client By Email Or Phone](actions/lookup-client-by-email-or-phone.md) | read |  |
| [Update Client Information](actions/update-client-information.md) | update |  |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create |  |
| [Delete Contact](actions/delete-contact.md) | delete |  |
| [Get Contact](actions/get-contact.md) | read |  |
| [Update Contact](actions/update-contact.md) | update |  |

