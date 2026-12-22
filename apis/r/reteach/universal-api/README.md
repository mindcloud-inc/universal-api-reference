# <img src="https://images.mindcloud.co/apps/icons/reteach_1774555257414.png" alt="Reteach logo" width="28" height="28"> Reteach: Universal API

Reteach is a learning platform for building academies, managing courses, and organizing participant learning experiences.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/reteach/latest
- **Category:** Human Resources / Learning (LMS)
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.reteach.com/
- **Vendor API docs:** https://api.reteach.io/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Customer](actions/get-customer.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reteach/actions/get-customer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerIdentifier": "2bf64377-4a26-4439-9c69-323b9111ea70"
  }
}'
```

## Actions (21)

### Academy

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Academy](actions/get-current-academy.md) | read |  |

### Course

| Action | Operation | Description |
| --- | --- | --- |
| [Get Course](actions/get-course.md) | read |  |
| [List Courses](actions/list-courses.md) | read |  |

### Course Invitation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Course Invitation](actions/get-course-invitation.md) | read |  |
| [List Course Invitations](actions/list-course-invitations.md) | read |  |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer](actions/get-customer.md) | read |  |
| [List Customers](actions/list-customers.md) | read |  |

### Customer Course Certificate

| Action | Operation | Description |
| --- | --- | --- |
| [List Customer Course Certificates](actions/list-customer-course-certificates.md) | read |  |

### Customer Export

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer Export](actions/get-customer-export.md) | read |  |
| [List Customer Exports](actions/list-customer-exports.md) | read |  |

### Customer Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer Group](actions/get-customer-group.md) | read |  |
| [List Customer Groups](actions/list-customer-groups.md) | read |  |

### Customer Import

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer Import](actions/get-customer-import.md) | read |  |
| [List Customer Imports](actions/list-customer-imports.md) | read |  |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Get E-Commerce Order](actions/get-e-commerce-order.md) | read |  |
| [List E-Commerce Orders](actions/list-e-commerce-orders.md) | read |  |

### Participation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Participation](actions/get-participation.md) | read |  |
| [List Participations](actions/list-participations.md) | read |  |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Tags](actions/list-tags.md) | read |  |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Get Webhook](actions/get-webhook.md) | read |  |
| [List Webhooks](actions/list-webhooks.md) | read |  |

