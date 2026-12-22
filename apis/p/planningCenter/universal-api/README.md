# <img src="https://images.mindcloud.co/apps/icons/planning-center_1773258893572.png" alt="Planning Center logo" width="28" height="28"> Planning Center: Universal API

Organize ministries, coordinate events, plan services, and connect your congregation

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/planningCenter/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.planningcenter.com
- **Vendor API docs:** https://api.planningcenteronline.com/docs/apps

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List People](actions/list-people.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/planningCenter/actions/list-people/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (23)

### Address

| Action | Operation | Description |
| --- | --- | --- |
| [List Person Addresses](actions/list-person-addresses.md) | read | Retrieves addresses for a person in Planning Center. |

### Campus

| Action | Operation | Description |
| --- | --- | --- |
| [List Campuses](actions/list-campuses.md) | read | Retrieves campuses from Planning Center. |

### Email

| Action | Operation | Description |
| --- | --- | --- |
| [List Person Emails](actions/list-person-emails.md) | read | Retrieves email addresses for a person in Planning Center. |

### Fielddatum

| Action | Operation | Description |
| --- | --- | --- |
| [List Person Field Data](actions/list-person-field-data.md) | read | Retrieves field data for a person in Planning Center. |

### Household

| Action | Operation | Description |
| --- | --- | --- |
| [Create Household](actions/create-household.md) | create | Creates a new household in Planning Center. |
| [Get Household](actions/get-household.md) | read | Retrieves a household from Planning Center. |
| [List Households](actions/list-households.md) | read | Retrieves households from Planning Center. |
| [List Person Households](actions/list-person-households.md) | read | Retrieves households for a person in Planning Center. |
| [Update Household](actions/update-household.md) | update | Updates an existing household in Planning Center. |

### Householdmembership

| Action | Operation | Description |
| --- | --- | --- |
| [Create Household Membership](actions/create-household-membership.md) | create | Creates a household membership in Planning Center. |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [Get List](actions/get-list.md) | read | Retrieves a list from Planning Center. |
| [List Lists](actions/list-lists.md) | read | Retrieves lists from Planning Center. |

### Listresult

| Action | Operation | Description |
| --- | --- | --- |
| [List List Results](actions/list-list-results.md) | read | Retrieves results for a list in Planning Center. |

### Note

| Action | Operation | Description |
| --- | --- | --- |
| [List Person Notes](actions/list-person-notes.md) | read | Retrieves notes for a person in Planning Center. |

### Person

| Action | Operation | Description |
| --- | --- | --- |
| [Create Person](actions/create-person.md) | create | Creates a new person in Planning Center. |
| [Get Person](actions/get-person.md) | read | Retrieves a person from Planning Center. |
| [List Household People](actions/list-household-people.md) | read | Retrieves people in a household from Planning Center. |
| [List People](actions/list-people.md) | read | Retrieves people from Planning Center. |
| [Update Person](actions/update-person.md) | update | Updates an existing person in Planning Center. |

### Phone Number

| Action | Operation | Description |
| --- | --- | --- |
| [List Person Phone Numbers](actions/list-person-phone-numbers.md) | read | Retrieves phone numbers for a person in Planning Center. |

### Workflow

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workflow](actions/get-workflow.md) | read | Retrieves a workflow from Planning Center. |
| [List Workflows](actions/list-workflows.md) | read | Retrieves workflows from Planning Center. |

### Workflowcard

| Action | Operation | Description |
| --- | --- | --- |
| [List Workflow Cards](actions/list-workflow-cards.md) | read | Retrieves workflow cards for a person in Planning Center. |

