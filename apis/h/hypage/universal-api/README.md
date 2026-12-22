# <img src="https://images.mindcloud.co/apps/icons/hypage-icon_1776722306333.png" alt="Hy.page logo" width="28" height="28"> Hy.page: Universal API

Hy.page is a creator commerce and bio-link platform for selling digital products, memberships, accepting donations and requests, collecting emails, and managing audience contacts.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/hypage/latest
- **Category:** Marketing
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://hy.page
- **Vendor API docs:** https://platform.hyax.com/api-docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List People](actions/list-people.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hypage/actions/list-people/run" \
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

### Appointments

| Action | Operation | Description |
| --- | --- | --- |
| [Book Meeting](actions/book-meeting.md) | create |  |
| [List Meeting Slots](actions/list-meeting-slots.md) | read |  |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create or Update Person](actions/create-or-update-person.md) | update |  |
| [Delete Person](actions/delete-person.md) | delete |  |
| [Get Person by Email](actions/get-person-by-email.md) | read |  |
| [Get Person by ID](actions/get-person-by-id.md) | read |  |
| [List People](actions/list-people.md) | read |  |
| [Unsubscribe Person](actions/unsubscribe-person.md) | update |  |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Post](actions/archive-post.md) | delete |  |
| [Create Post](actions/create-post.md) | create |  |
| [Get Post](actions/get-post.md) | read |  |
| [List Posts](actions/list-posts.md) | read |  |
| [Update Post](actions/update-post.md) | update |  |

### Emails

| Action | Operation | Description |
| --- | --- | --- |
| [Enroll in Sequence](actions/enroll-in-sequence.md) | create |  |
| [Send Transactional Email](actions/send-transactional-email.md) | create |  |

### Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Get Post Creation Job Status](actions/get-post-creation-job-status.md) | read |  |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order](actions/create-order.md) | create |  |
| [Get Order](actions/get-order.md) | read |  |
| [List Orders](actions/list-orders.md) | read |  |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product](actions/get-product.md) | read |  |
| [List Products](actions/list-products.md) | read |  |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Add Tags](actions/add-tags.md) | update |  |
| [Remove Tags](actions/remove-tags.md) | update |  |

### Touchpoints

| Action | Operation | Description |
| --- | --- | --- |
| [List Touchpoints](actions/list-touchpoints.md) | read |  |

