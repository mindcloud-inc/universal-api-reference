# <img src="https://images.mindcloud.co/apps/icons/qualiobee_1774907323366.jpeg" alt="Qualiobee logo" width="28" height="28"> Qualiobee: Universal API

Manage training sessions, learners, customers, and compliance workflows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/qualiobee/latest
- **Category:** Human Resources / Learning (LMS)
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.qualiobee.fr/
- **Vendor API docs:** https://app.qualiobee.fr/api/doc/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Customers](actions/list-customers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/qualiobee/actions/list-customers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationUuid": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Convention

| Action | Operation | Description |
| --- | --- | --- |
| [Get Convention](actions/get-convention.md) | read | Retrieves a convention from Qualiobee. |
| [List Conventions](actions/list-conventions.md) | read | Retrieves conventions from Qualiobee. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in Qualiobee. |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from Qualiobee. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from Qualiobee. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in Qualiobee. |

### Formation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Formation](actions/create-formation.md) | create | Creates a new formation in Qualiobee. |
| [Get Formation](actions/get-formation.md) | read | Retrieves a formation from Qualiobee. |
| [List Formations](actions/list-formations.md) | read | Retrieves formations from Qualiobee. |
| [Update Formation](actions/update-formation.md) | update | Updates an existing formation in Qualiobee. |

### Learner

| Action | Operation | Description |
| --- | --- | --- |
| [Create Learner](actions/create-learner.md) | create | Creates a new learner in Qualiobee. |
| [Get Learner](actions/get-learner.md) | read | Retrieves a learner from Qualiobee. |
| [List Learners](actions/list-learners.md) | read | Retrieves learners from Qualiobee. |
| [Update Learner](actions/update-learner.md) | update | Updates an existing learner in Qualiobee. |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [Create Location](actions/create-location.md) | create | Creates a new location in Qualiobee. |
| [Get Location](actions/get-location.md) | read | Retrieves a location from Qualiobee. |
| [List Locations](actions/list-locations.md) | read | Retrieves locations from Qualiobee. |
| [Update Location](actions/update-location.md) | update | Updates an existing location in Qualiobee. |

### Qualiobee

| Action | Operation | Description |
| --- | --- | --- |
| [Get Qualiobee Account](actions/get-qualiobee-account.md) | read | Retrieves a Qualiobee account by UUID. |

### Session

| Action | Operation | Description |
| --- | --- | --- |
| [Create Session](actions/create-session.md) | create | Creates a new session in Qualiobee. |
| [Get Session](actions/get-session.md) | read | Retrieves a session from Qualiobee. |
| [List Sessions](actions/list-sessions.md) | read | Retrieves sessions from Qualiobee. |
| [Start Session](actions/start-session.md) | update | Starts an existing session in Qualiobee. |
| [Update Session](actions/update-session.md) | update | Updates an existing session in Qualiobee. |

