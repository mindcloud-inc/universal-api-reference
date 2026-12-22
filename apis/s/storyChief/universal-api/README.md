# <img src="https://images.mindcloud.co/apps/icons/story-chief_1778083178178.png" alt="StoryChief logo" width="28" height="28"> StoryChief: Universal API

Plan, create, publish, and analyze content campaigns

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/storyChief/latest
- **Category:** Marketing
- **Actions:** 35
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.storychief.io/
- **Vendor API docs:** https://developers.storychief.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/storyChief/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (35)

### Author

| Action | Operation | Description |
| --- | --- | --- |
| [Create Author](actions/create-author.md) | create | Creates a new author in StoryChief. |
| [Delete Author](actions/delete-author.md) | delete | Deletes an author from StoryChief. |
| [Get Author](actions/get-author.md) | read | Retrieves an author from StoryChief. |
| [List Authors](actions/list-authors.md) | read | Retrieves authors from StoryChief. |
| [Update Author](actions/update-author.md) | update | Updates an existing author in StoryChief. |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [Create Category](actions/create-category.md) | create | Creates a new category in StoryChief. |
| [Delete Category](actions/delete-category.md) | delete | Deletes a category from StoryChief. |
| [Get Category](actions/get-category.md) | read | Retrieves a category from StoryChief. |
| [List Categories](actions/list-categories.md) | read | Retrieves categories from StoryChief. |
| [Update Category](actions/update-category.md) | update | Updates an existing category in StoryChief. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from StoryChief. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from StoryChief. |
| [Search Contact](actions/search-contact.md) | read | Finds contacts in StoryChief. |

### Contact List

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact List](actions/get-contact-list.md) | read | Retrieves a contact list from StoryChief. |
| [List Contact Lists](actions/list-contact-lists.md) | read | Retrieves contact lists from StoryChief. |

### Destination

| Action | Operation | Description |
| --- | --- | --- |
| [Get Destination](actions/get-destination.md) | read | Retrieves a destination from StoryChief. |
| [List Destinations](actions/list-destinations.md) | read | Retrieves destinations from StoryChief. |

### Destination Webhook Payload

| Action | Operation | Description |
| --- | --- | --- |
| [Get Story Destination Webhook Payload](actions/get-story-destination-webhook-payload.md) | read | Retrieves a story destination webhook payload from StoryChief. |

### Post

| Action | Operation | Description |
| --- | --- | --- |
| [Create Post](actions/create-post.md) | create | Creates a new post in StoryChief. |
| [Get Post](actions/get-post.md) | read | Retrieves a post from StoryChief. |
| [List Posts](actions/list-posts.md) | read | Retrieves posts from StoryChief. |

### Story

| Action | Operation | Description |
| --- | --- | --- |
| [Create Story](actions/create-story.md) | create | Creates a new story in StoryChief. |
| [Get Story](actions/get-story.md) | read | Retrieves a story from StoryChief. |
| [List Stories](actions/list-stories.md) | read | Retrieves stories from StoryChief. |
| [Update Story](actions/update-story.md) | update | Updates an existing story in StoryChief. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a new tag in StoryChief. |
| [Delete Tag](actions/delete-tag.md) | delete | Deletes a tag from StoryChief. |
| [Get Tag](actions/get-tag.md) | read | Retrieves a tag from StoryChief. |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from StoryChief. |
| [Update Tag](actions/update-tag.md) | update | Updates an existing tag in StoryChief. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a new user in StoryChief. |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from StoryChief. |
| [Get User](actions/get-user.md) | read | Retrieves a user from StoryChief. |
| [List Users](actions/list-users.md) | read | Retrieves users from StoryChief. |
| [Update User](actions/update-user.md) | update | Updates an existing user in StoryChief. |

