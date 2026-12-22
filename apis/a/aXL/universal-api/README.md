# <img src="https://images.mindcloud.co/apps/icons/a-xl_1787924163828.png" alt="AXL logo" width="28" height="28"> AXL: Universal API

Manage contacts, courses, products, orders, payments, and automations

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/aXL/latest
- **Category:** Commerce
- **Actions:** 12
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://axl.tech
- **Vendor API docs:** https://axl.tech/developers/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Courses](actions/get-courses.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aXL/actions/get-courses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fields": "{id,name,isPublished}"
  },
  "limit": 25,
  "offset": 0
}'
```

## Actions (12)

### Certificate

| Action | Operation | Description |
| --- | --- | --- |
| [Get Certificates](actions/get-certificates.md) | read |  |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contacts](actions/get-contacts.md) | read |  |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact](actions/get-contact.md) | read |  |

### Course Category

| Action | Operation | Description |
| --- | --- | --- |
| [Get Course Categories](actions/get-course-categories.md) | read |  |

### Library

| Action | Operation | Description |
| --- | --- | --- |
| [Get Libraries](actions/get-libraries.md) | read |  |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Get Orders](actions/get-orders.md) | read |  |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Get Courses](actions/get-courses.md) | read |  |

### Partner Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Get Partner Transactions](actions/get-partner-transactions.md) | read |  |

### Partnership Member

| Action | Operation | Description |
| --- | --- | --- |
| [Get Partnership Members](actions/get-partnership-members.md) | read |  |

### Payment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Payments](actions/get-payments.md) | read |  |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Get Products](actions/get-products.md) | read |  |

### Task Verification

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tasks](actions/get-tasks.md) | read |  |

