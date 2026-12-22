# <img src="https://images.mindcloud.co/apps/icons/idar-qeta-ks-logos_1775842369506.jpeg" alt="4HSE logo" width="28" height="28"> 4HSE: Universal API

Manage workplace safety deadlines, risks, and activities

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/hSE/latest
- **Category:** IT Operations / Security & Compliance
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.4hse.com/en
- **Vendor API docs:** https://docs.4hse.com/en/dev/guides/using-rest-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Action Sessions](actions/list-action-sessions.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hSE/actions/list-action-sessions/run" \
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

### Action

| Action | Operation | Description |
| --- | --- | --- |
| [Create Action](actions/create-action.md) | create | Creates a new action in 4HSE. |
| [List Actions](actions/list-actions.md) | read | Retrieves actions from 4HSE. |
| [Update Action](actions/update-action.md) | update | Updates an existing action in 4HSE. |
| [View Action](actions/view-action.md) | read | Retrieves an action from 4HSE. |

### Action Session

| Action | Operation | Description |
| --- | --- | --- |
| [Create Action Session](actions/create-action-session.md) | create | Creates a new action session in 4HSE. |
| [List Action Sessions](actions/list-action-sessions.md) | read | Retrieves action sessions from 4HSE. |
| [Update Action Session](actions/update-action-session.md) | update | Updates an existing action session in 4HSE. |

### Action Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Create Action Subscription](actions/create-action-subscription.md) | create | Creates a new action subscription in 4HSE. |
| [List Action Subscriptions](actions/list-action-subscriptions.md) | read | Retrieves action subscriptions from 4HSE. |
| [Update Action Subscription](actions/update-action-subscription.md) | update | Updates an existing action subscription in 4HSE. |

### Certificate

| Action | Operation | Description |
| --- | --- | --- |
| [Create Certificate](actions/create-certificate.md) | create | Creates a new certificate in 4HSE. |
| [List Certificates](actions/list-certificates.md) | read | Retrieves certificates from 4HSE. |
| [Update Certificate](actions/update-certificate.md) | update | Updates an existing certificate in 4HSE. |
| [View Certificate](actions/view-certificate.md) | read | Retrieves a certificate from 4HSE. |

### Certificate Action Link

| Action | Operation | Description |
| --- | --- | --- |
| [Create Certificate Action Link](actions/create-certificate-action-link.md) | create | Creates a new certificate-action link in 4HSE. |
| [List Certificate Action Links](actions/list-certificate-action-links.md) | read | Retrieves certificate-action links from 4HSE. |

### Demand

| Action | Operation | Description |
| --- | --- | --- |
| [Create Demand](actions/create-demand.md) | create | Creates a new demand in 4HSE. |

### Equipment

| Action | Operation | Description |
| --- | --- | --- |
| [List Equipment](actions/list-equipment.md) | read | Retrieves equipment from 4HSE. |

### Incident

| Action | Operation | Description |
| --- | --- | --- |
| [Create Incident](actions/create-incident.md) | create | Creates a new incident in 4HSE. |
| [List Incidents](actions/list-incidents.md) | read | Retrieves incidents from 4HSE. |

### Office

| Action | Operation | Description |
| --- | --- | --- |
| [Create Office](actions/create-office.md) | create | Creates a new office in 4HSE. |
| [List Offices](actions/list-offices.md) | read | Retrieves offices from 4HSE. |
| [Update Office](actions/update-office.md) | update | Updates an existing office in 4HSE. |
| [View Office](actions/view-office.md) | read | Retrieves an office from 4HSE. |

### Person

| Action | Operation | Description |
| --- | --- | --- |
| [Create Person](actions/create-person.md) | create | Creates a new person in 4HSE. |
| [Historicize Person](actions/historicize-person.md) | update | Updates an existing person in 4HSE by historicizing it. |
| [List People](actions/list-people.md) | read | Retrieves people from 4HSE. |
| [Update Person](actions/update-person.md) | update | Updates an existing person in 4HSE. |
| [View Person](actions/view-person.md) | read | Retrieves a person from 4HSE. |

### Personoffice Assignment

| Action | Operation | Description |
| --- | --- | --- |
| [Create PersonOffice Assignment](actions/create-person-office-assignment.md) | create | Creates a new person-office assignment in 4HSE. |
| [List PersonOffice Assignments](actions/list-person-office-assignments.md) | read | Retrieves person-office assignments from 4HSE. |
| [Update PersonOffice Assignment](actions/update-person-office-assignment.md) | update | Updates an existing person-office assignment in 4HSE. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in 4HSE. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from 4HSE. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in 4HSE. |

### Session Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Create Session Subscription](actions/create-session-subscription.md) | create | Creates a new session subscription in 4HSE. |
| [List Session Subscriptions](actions/list-session-subscriptions.md) | read | Retrieves session subscriptions from 4HSE. |

### Work Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Work Group](actions/create-work-group.md) | create | Creates a new work group in 4HSE. |
| [List Work Groups](actions/list-work-groups.md) | read | Retrieves work groups from 4HSE. |

### Work Group Person

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Person To Work Group](actions/assign-person-to-work-group.md) | create | Creates a new work group assignment in 4HSE. |

