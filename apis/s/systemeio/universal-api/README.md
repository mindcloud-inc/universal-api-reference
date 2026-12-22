# <img src="https://images.mindcloud.co/apps/icons/systemeio_1772654914789.png" alt="Systeme.io logo" width="28" height="28"> Systeme.io: Universal API

Build funnels, send campaigns, automate marketing, and sell courses.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/systemeio/latest
- **Category:** Marketing
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://systeme.io
- **Vendor API docs:** https://developer.systeme.io/reference/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Tags](actions/list-tags.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/systemeio/actions/list-tags/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (31)

### Community

| Action | Operation | Description |
| --- | --- | --- |
| [List Communities](actions/list-communities.md) | read | Retrieves the collection of communities from Systeme.io. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contact Tag](actions/add-contact-tag.md) | update | Assigns a tag to a contact in Systeme.io. |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Systeme.io. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from Systeme.io. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact resource from Systeme.io. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves the collection of contacts from Systeme.io. |
| [Remove Contact Tag](actions/remove-contact-tag.md) | delete | Removes a tag from a contact in Systeme.io. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Systeme.io. |

### Contact Field

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact Field](actions/create-contact-field.md) | create | Creates a contact field in Systeme.io. |
| [Delete Contact Field](actions/delete-contact-field.md) | delete | Deletes an existing contact field from Systeme.io. |
| [List Contact Fields](actions/list-contact-fields.md) | read | Retrieves the collection of contact fields from Systeme.io. |
| [Update Contact Field](actions/update-contact-field.md) | update | Updates an existing contact field in Systeme.io. |

### Course

| Action | Operation | Description |
| --- | --- | --- |
| [List Courses](actions/list-courses.md) | read | Retrieves the collection of courses from Systeme.io. |

### Enrollment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Course Enrollment](actions/create-course-enrollment.md) | create | Creates a course enrollment in Systeme.io. |
| [Delete Enrollment](actions/delete-enrollment.md) | delete | Deletes an existing enrollment from Systeme.io. |
| [List Enrollments](actions/list-enrollments.md) | read | Retrieves the collection of enrollments from Systeme.io. |

### Membership

| Action | Operation | Description |
| --- | --- | --- |
| [Create Community Membership](actions/create-community-membership.md) | create | Creates a membership in a Systeme.io community. |
| [Delete Community Membership](actions/delete-community-membership.md) | delete | Deletes an existing community membership from Systeme.io. |
| [List Community Memberships](actions/list-community-memberships.md) | read | Retrieves the collection of community memberships from Systeme.io. |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Subscription](actions/cancel-subscription.md) | update | Cancels an existing subscription in Systeme.io. |
| [List Payment Subscriptions](actions/list-payment-subscriptions.md) | read | Retrieves payment subscriptions from Systeme.io for a contact. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a new tag in Systeme.io. |
| [Delete Tag](actions/delete-tag.md) | delete | Deletes an existing tag from Systeme.io. |
| [Get Tag](actions/get-tag.md) | read | Retrieves a tag resource from Systeme.io. |
| [List Tags](actions/list-tags.md) | read | Retrieves the collection of tags from Systeme.io. |
| [Update Tag](actions/update-tag.md) | update | Updates an existing tag in Systeme.io. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Systeme.io. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from Systeme.io. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook resource from Systeme.io. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves the collection of webhooks from Systeme.io. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in Systeme.io. |

