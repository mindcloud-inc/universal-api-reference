# <img src="https://images.mindcloud.co/apps/icons/marketing-master-io_1777060421589.png" alt="Marketing Master IO logo" width="28" height="28"> Marketing Master IO: Universal API

Manage contacts, subscribers, chatbots, and Facebook pages

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/marketingMasterIO/latest
- **Category:** Marketing
- **Actions:** 37
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://marketingmaster.io/
- **Vendor API docs:** https://developers.marketingmaster.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Validate Access Token](actions/validate-access-token.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/marketingMasterIO/actions/validate-access-token/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (37)

### Access Token

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Access Token](actions/validate-access-token.md) | read | Validates an access token in Marketing Master IO. |

### Chat Sequence

| Action | Operation | Description |
| --- | --- | --- |
| [Get Chat Sequence](actions/get-chat-sequence.md) | read | Retrieves a chat sequence from Marketing Master IO. |
| [List Chat Sequences](actions/list-chat-sequences.md) | read | Retrieves chat sequences from Marketing Master IO. |

### Chat Sequence Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Opt In Chat Sequence Subscriber](actions/opt-in-chat-sequence-subscriber.md) | update | Opts a subscriber into a chat sequence in Marketing Master IO. |
| [Opt Out Chat Sequence Subscriber](actions/opt-out-chat-sequence-subscriber.md) | update | Removes a subscriber from a chat sequence in Marketing Master IO. |

### Chatbot Flow

| Action | Operation | Description |
| --- | --- | --- |
| [Get Chatbot Flow](actions/get-chatbot-flow.md) | read | Retrieves a chatbot flow from Marketing Master IO. |
| [List Chatbot Flows](actions/list-chatbot-flows.md) | read | Retrieves chatbot flows from Marketing Master IO. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Marketing Master IO. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from Marketing Master IO. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Marketing Master IO. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Marketing Master IO. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Marketing Master IO. |

### Contact Book

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact Book](actions/create-contact-book.md) | create | Creates a new contact book in Marketing Master IO. |
| [Delete Contact Book](actions/delete-contact-book.md) | delete | Deletes an existing contact book from Marketing Master IO. |
| [Get Contact Book](actions/get-contact-book.md) | read | Retrieves a contact book from Marketing Master IO. |
| [List Contact Books](actions/list-contact-books.md) | read | Retrieves contact books from Marketing Master IO. |
| [Update Contact Book](actions/update-contact-book.md) | update | Updates an existing contact book in Marketing Master IO. |

### Contact Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact Tag](actions/create-contact-tag.md) | create | Creates a new contact tag in Marketing Master IO. |
| [Delete Contact Tag](actions/delete-contact-tag.md) | delete | Deletes an existing contact tag from Marketing Master IO. |
| [Get Contact Tag](actions/get-contact-tag.md) | read | Retrieves a contact tag from Marketing Master IO. |
| [List Contact Tags](actions/list-contact-tags.md) | read | Retrieves contact tags from Marketing Master IO. |

### Custom Variable

| Action | Operation | Description |
| --- | --- | --- |
| [Get Custom Variable](actions/get-custom-variable.md) | read | Retrieves a custom variable from Marketing Master IO. |
| [List Custom Variables](actions/list-custom-variables.md) | read | Retrieves custom variables from Marketing Master IO. |

### Facebook Page

| Action | Operation | Description |
| --- | --- | --- |
| [Disable Facebook Page](actions/disable-facebook-page.md) | update | Disables an imported Facebook page in Marketing Master IO. |
| [Enable Facebook Page](actions/enable-facebook-page.md) | update | Enables an imported Facebook page in Marketing Master IO. |
| [Get Facebook Page](actions/get-facebook-page.md) | read | Retrieves an imported Facebook page from Marketing Master IO. |
| [List Facebook Pages](actions/list-facebook-pages.md) | read | Retrieves imported Facebook pages from Marketing Master IO. |

### Google Sheet

| Action | Operation | Description |
| --- | --- | --- |
| [Get Google Sheet](actions/get-google-sheet.md) | read | Retrieves a Google Sheet from Marketing Master IO. |
| [List Google Sheets](actions/list-google-sheets.md) | read | Retrieves imported Google Sheets from Marketing Master IO. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send Custom Message](actions/send-custom-message.md) | create | Sends a custom message to a subscriber in Marketing Master IO. |
| [Send Flow Message](actions/send-flow-message.md) | create | Sends a flow message to a subscriber in Marketing Master IO. |

### Messenger Subscriber

| Action | Operation | Description |
| --- | --- | --- |
| [Add Subscriber Tag](actions/add-subscriber-tag.md) | update | Adds a tag to a Messenger subscriber in Marketing Master IO. |
| [Add Subscriber User Data](actions/add-subscriber-user-data.md) | update | Adds user data to a Messenger subscriber in Marketing Master IO. |
| [Get Messenger Subscriber](actions/get-messenger-subscriber.md) | read | Retrieves a Messenger subscriber from Marketing Master IO. |
| [List Messenger Subscribers](actions/list-messenger-subscribers.md) | read | Retrieves Messenger subscribers from Marketing Master IO. |
| [Remove Subscriber Tag](actions/remove-subscriber-tag.md) | update | Removes a tag from a Messenger subscriber in Marketing Master IO. |
| [Remove Subscriber User Data](actions/remove-subscriber-user-data.md) | update | Removes user data from a Messenger subscriber in Marketing Master IO. |

