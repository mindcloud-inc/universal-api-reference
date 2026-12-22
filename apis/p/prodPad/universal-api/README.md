# <img src="https://images.mindcloud.co/apps/icons/prod-pad_1774463345006.png" alt="ProdPad logo" width="28" height="28"> ProdPad: Universal API

Manage product feedback, ideas, and roadmaps

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/prodPad/latest
- **Category:** Productivity / Project Management
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.prodpad.com
- **Vendor API docs:** https://app.swaggerhub.com/apis-docs/ProdPad/prodpad/1.1.4

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Ideas](actions/list-ideas.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/prodPad/actions/list-ideas/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company](actions/create-company.md) | create | Creates a new company in ProdPad. |
| [Get Company](actions/get-company.md) | read | Retrieves a company from ProdPad. |
| [List Companies](actions/list-companies.md) | read | Retrieves companies from ProdPad. |
| [Update Company](actions/update-company.md) | update | Updates an existing company in ProdPad. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in ProdPad. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from ProdPad. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from ProdPad. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in ProdPad. |

### Feedback

| Action | Operation | Description |
| --- | --- | --- |
| [Create Feedback](actions/create-feedback.md) | create | Creates new feedback in ProdPad. |
| [Get Feedback](actions/get-feedback.md) | read | Retrieves feedback from ProdPad. |
| [List Feedback](actions/list-feedback.md) | read | Retrieves feedback from ProdPad. |
| [Update Feedback](actions/update-feedback.md) | update | Updates existing feedback in ProdPad. |

### Idea

| Action | Operation | Description |
| --- | --- | --- |
| [Create Idea](actions/create-idea.md) | create | Creates a new idea in ProdPad. |
| [Get Idea](actions/get-idea.md) | read | Retrieves an idea from ProdPad. |
| [List Ideas](actions/list-ideas.md) | read | Retrieves ideas from ProdPad. |
| [Update Idea](actions/update-idea.md) | update | Updates an existing idea in ProdPad. |

### Objective

| Action | Operation | Description |
| --- | --- | --- |
| [Create Objective](actions/create-objective.md) | create | Creates a new objective in ProdPad. |
| [Get Objective](actions/get-objective.md) | read | Retrieves an objective from ProdPad. |
| [List Objectives](actions/list-objectives.md) | read | Retrieves objectives from ProdPad. |
| [Update Objective](actions/update-objective.md) | update | Updates an existing objective in ProdPad. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product](actions/get-product.md) | read | Retrieves a product from ProdPad. |
| [List Products](actions/list-products.md) | read | Retrieves products from ProdPad. |

### User Story

| Action | Operation | Description |
| --- | --- | --- |
| [Create User Story](actions/create-user-story.md) | create | Creates a new user story in ProdPad. |
| [List User Stories](actions/list-user-stories.md) | read | Retrieves user stories from ProdPad. |

