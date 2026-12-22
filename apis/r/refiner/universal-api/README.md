# <img src="https://images.mindcloud.co/apps/icons/refiner_1774044610976.png" alt="Refiner logo" width="28" height="28"> Refiner: Universal API

Create surveys, collect responses, and analyze customer feedback

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/refiner/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 17
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://refiner.io
- **Vendor API docs:** https://refiner.io/docs/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Info](actions/get-account-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/refiner/actions/get-account-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (17)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Info](actions/get-account-info.md) | read | Retrieves information about your Refiner account. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes a contact from Refiner by ID or email. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Refiner by ID or email. |
| [Identify User](actions/identify-user.md) | create | Creates or updates a user in Refiner. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from your Refiner account. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Track Event](actions/track-event.md) | create | Tracks a user event in Refiner. |

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Form](actions/delete-form.md) | delete | Archives an existing form in Refiner. |
| [Duplicate Form](actions/duplicate-form.md) | create | Creates a duplicate of a form in Refiner. |
| [List Forms](actions/list-forms.md) | read | Retrieves forms from your Refiner account. |
| [Publish Form](actions/publish-form.md) | update | Publishes or unpublishes a form in Refiner. |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Reporting](actions/get-reporting.md) | read | Retrieves survey reporting data from Refiner. |

### Response

| Action | Operation | Description |
| --- | --- | --- |
| [List Responses](actions/list-responses.md) | read | Retrieves survey views and responses from Refiner. |
| [Store Responses](actions/store-responses.md) | create | Stores survey response data in Refiner. |
| [Tag Responses](actions/tag-responses.md) | update | Updates tags on survey responses in Refiner. |

### Segment

| Action | Operation | Description |
| --- | --- | --- |
| [Add User to Segment](actions/add-user-to-segment.md) | create | Adds a user to a manual segment in Refiner. |
| [List Segments](actions/list-segments.md) | read | Retrieves segments from your Refiner account. |
| [Remove User from Segment](actions/remove-user-from-segment.md) | delete | Removes a user from a manual segment in Refiner. |

