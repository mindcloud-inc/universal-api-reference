# <img src="https://images.mindcloud.co/apps/icons/trust-icon_1775506709109.png" alt="Trust logo" width="28" height="28"> Trust: Universal API

Trust Public API for workspaces, campaigns, contacts, media uploads, testimonials, and widgets.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/trust/latest
- **Category:** Marketing
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://usetrust.io
- **Vendor API docs:** https://api-docs.usetrust.io

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Workspaces](actions/list-workspaces.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trust/actions/list-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns from a Trust workspace. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Trust. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from Trust. |
| [Find Contact By Email](actions/find-contact-by-email.md) | read | Finds contacts in Trust by email address. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Trust. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from a Trust workspace. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Trust. |

### Custom Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Testimonial To Widget](actions/assign-testimonial-to-widget.md) | update | Assigns a testimonial to a Trust widget. |
| [Create Testimonial](actions/create-testimonial.md) | create | Creates a new testimonial in Trust. |
| [Delete Testimonial](actions/delete-testimonial.md) | delete | Deletes an existing testimonial from Trust. |
| [Get Testimonial](actions/get-testimonial.md) | read | Retrieves a testimonial from Trust. |
| [List Testimonials](actions/list-testimonials.md) | read | Retrieves testimonials from a Trust workspace. |
| [List Widgets](actions/list-widgets.md) | read | Retrieves testimonial widgets from Trust. |
| [Remove Testimonial From Widget](actions/remove-testimonial-from-widget.md) | update | Removes a testimonial from a Trust widget. |
| [Update Testimonial](actions/update-testimonial.md) | update | Updates an existing testimonial in Trust. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Contact Image](actions/upload-contact-image.md) | create | Uploads a testimonial image to Trust. |
| [Upload Media Image](actions/upload-media-image.md) | create | Uploads an image for the Trust video editor. |
| [Upload Small Video](actions/upload-small-video.md) | create | Uploads a small testimonial video to Trust. |
| [Upload Video](actions/upload-video.md) | create | Uploads a testimonial video to Trust. |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [List Workspaces](actions/list-workspaces.md) | read | Retrieves workspaces from Trust. |

