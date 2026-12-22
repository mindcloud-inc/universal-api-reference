# <img src="https://images.mindcloud.co/apps/icons/stackoverflow_1776343195839.png" alt="Stackoverflow logo" width="28" height="28"> Stackoverflow: Universal API

Access Stack Exchange network data and moderation-safe write operations across Stack Overflow and other Stack Exchange sites.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/stackoverflow/latest
- **Actions:** 143
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://stackoverflow.com
- **Vendor API docs:** https://api.stackexchange.com/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Authenticated User](actions/get-authenticated-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stackoverflow/actions/get-authenticated-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "site": "string"
  }
}'
```

## Actions (143)

### Access Token

| Action | Operation | Description |
| --- | --- | --- |
| [Deauthenticate Access Tokens](actions/deauthenticate-access-tokens.md) | read | Deauthenticates application access tokens in Stackoverflow. |
| [Invalidate Access Tokens](actions/invalidate-access-tokens.md) | read | Invalidates existing access tokens in Stackoverflow. |
| [Read Access Tokens](actions/read-access-tokens.md) | read | Retrieves specific access token details from Stackoverflow. |

### Achievement

| Action | Operation | Description |
| --- | --- | --- |
| [List User Achievements](actions/list-user-achievements.md) | read | Retrieves a user's achievements from Stackoverflow. |

### Answer

| Action | Operation | Description |
| --- | --- | --- |
| [Accept Answer](actions/accept-answer.md) | update | Accepts an existing answer in Stackoverflow. |
| [Create Answer](actions/create-answer.md) | create | Creates a new answer in Stackoverflow. |
| [Create Answer Flag](actions/create-answer-flag.md) | create | Creates a flag for an answer in Stackoverflow. |
| [Delete Answer](actions/delete-answer.md) | delete | Deletes an existing answer from Stackoverflow. |
| [Downvote Answer](actions/downvote-answer.md) | update | Adds a downvote to an answer in Stackoverflow. |
| [Edit Answer](actions/edit-answer.md) | update | Updates an existing answer in Stackoverflow. |
| [Get Answers](actions/get-answers.md) | read | Retrieves specific answers from Stackoverflow. |
| [List Answers](actions/list-answers.md) | read | Retrieves answers from Stackoverflow. |
| [List Collective Answers](actions/list-collective-answers.md) | read | Retrieves answers for collectives from Stackoverflow. |
| [List Question Answers](actions/list-question-answers.md) | read | Retrieves answers for questions from Stackoverflow. |
| [List User Answers](actions/list-user-answers.md) | read | Retrieves answers for specific users from Stackoverflow. |
| [Recommend Answer](actions/recommend-answer.md) | update | Recommends an existing answer in Stackoverflow. |
| [List Top Answers In Tags By User](actions/top-user-answers-in-tags.md) | read | Retrieves a user's top answers in tags from Stackoverflow. |
| [Undo Answer Acceptance](actions/undo-accept-answer.md) | update | Removes acceptance from an answer in Stackoverflow. |
| [Undo Answer Downvote](actions/undo-downvote-answer.md) | update | Removes a downvote from an answer in Stackoverflow. |
| [Undo Answer Recommendation](actions/undo-recommend-answer.md) | update | Removes an answer recommendation in Stackoverflow. |
| [Undo Answer Upvote](actions/undo-upvote-answer.md) | update | Removes an upvote from an answer in Stackoverflow. |
| [Upvote Answer](actions/upvote-answer.md) | update | Adds an upvote to an answer in Stackoverflow. |

### Badge

| Action | Operation | Description |
| --- | --- | --- |
| [Get Badges](actions/get-badges.md) | read | Retrieves specific badges from Stackoverflow. |
| [List Badge Recipients](actions/list-badge-recipients.md) | read | Retrieves badge recipients from Stackoverflow. |
| [List Badge Recipients By Badge](actions/list-badge-recipients-by-badge.md) | read | Retrieves badge recipients for specific badges from Stackoverflow. |
| [List Badges](actions/list-badges.md) | read | Retrieves badges from Stackoverflow. |
| [List Badges By Name](actions/list-badges-by-name.md) | read | Retrieves badges by name from Stackoverflow. |
| [List Badges By Tag](actions/list-badges-by-tag.md) | read | Retrieves badges by tag from Stackoverflow. |
| [List User Badges](actions/list-user-badges.md) | read | Retrieves badges for specific users from Stackoverflow. |

### Close Option

| Action | Operation | Description |
| --- | --- | --- |
| [List Question Close Options](actions/question-close-options.md) | read | Retrieves question close options from Stackoverflow. |

### Collective

| Action | Operation | Description |
| --- | --- | --- |
| [Get Collectives](actions/get-collectives.md) | read | Retrieves specific collectives from Stackoverflow. |
| [List Collectives](actions/list-collectives.md) | read | Retrieves collectives from Stackoverflow. |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Comment](actions/create-comment.md) | create | Creates a new comment in Stackoverflow. |
| [Create Comment Flag](actions/create-comment-flag.md) | create | Creates a flag for a comment in Stackoverflow. |
| [Delete Comment](actions/delete-comment.md) | delete | Deletes an existing comment from Stackoverflow. |
| [Edit Comment](actions/edit-comment.md) | update | Updates an existing comment in Stackoverflow. |
| [Get Comments](actions/get-comments.md) | read | Retrieves specific comments from Stackoverflow. |
| [List Answer Comments](actions/list-answer-comments.md) | read | Retrieves comments for answers from Stackoverflow. |
| [List Comments](actions/list-comments.md) | read | Retrieves comments from Stackoverflow. |
| [List Comments By User To User](actions/list-comments-by-user-to-user.md) | read | Retrieves comments from one user to another from Stackoverflow. |
| [List Post Comments](actions/list-post-comments.md) | read | Retrieves comments for posts from Stackoverflow. |
| [List Question Comments](actions/list-question-comments.md) | read | Retrieves comments for questions from Stackoverflow. |
| [List User Comments](actions/list-user-comments.md) | read | Retrieves comments for specific users from Stackoverflow. |
| [List Mentioned Comments](actions/mentions-on-users.md) | read | Retrieves comments that mention users from Stackoverflow. |
| [Undo Comment Upvote](actions/undo-upvote-comment.md) | update | Removes an upvote from a comment in Stackoverflow. |
| [Upvote Comment](actions/upvote-comment.md) | update | Adds an upvote to a comment in Stackoverflow. |

### Error

| Action | Operation | Description |
| --- | --- | --- |
| [Get Error Definition](actions/get-error-definition.md) | read | Retrieves an API error definition from Stackoverflow. |
| [List Errors](actions/list-errors.md) | read | Retrieves API error definitions from Stackoverflow. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Events](actions/events.md) | read | Retrieves recent events from Stackoverflow. |

### Filter

| Action | Operation | Description |
| --- | --- | --- |
| [Create Filter](actions/create-filter.md) | read | Creates a custom filter in Stackoverflow. |
| [Read Filter](actions/read-filter.md) | read | Retrieves specific filter details from Stackoverflow. |

### Flag Option

| Action | Operation | Description |
| --- | --- | --- |
| [List Answer Flag Options](actions/list-answer-flag-options.md) | read | Retrieves answer flag options from Stackoverflow. |
| [List Comment Flag Options](actions/list-comment-flag-options.md) | read | Retrieves comment flag options from Stackoverflow. |
| [List Question Flag Options](actions/question-flag-options.md) | read | Retrieves question flag options from Stackoverflow. |

### Inbox Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Inbox Items](actions/inbox.md) | read | Retrieves inbox items from Stackoverflow. |
| [List Unread Inbox Items](actions/inbox-unread.md) | read | Retrieves unread inbox items from Stackoverflow. |
| [List User Inbox](actions/user-inbox.md) | read | Retrieves a user's inbox from Stackoverflow. |
| [List User Unread Inbox](actions/user-unread-inbox.md) | read | Retrieves a user's unread inbox items from Stackoverflow. |

### Info

| Action | Operation | Description |
| --- | --- | --- |
| [Get Site Info](actions/get-site-info.md) | read | Retrieves specific site information from Stackoverflow. |

### Merge Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Merge History](actions/merge-history.md) | read | Retrieves user account merge history from Stackoverflow. |

### Network Activity

| Action | Operation | Description |
| --- | --- | --- |
| [List User Network Activity](actions/users-network-activity.md) | read | Retrieves a user's network activity from Stackoverflow. |

### Notification

| Action | Operation | Description |
| --- | --- | --- |
| [List Notifications](actions/notifications.md) | read | Retrieves notifications from Stackoverflow. |
| [List Unread Notifications](actions/unread-notifications.md) | read | Retrieves unread notifications from Stackoverflow. |
| [List User Notifications](actions/user-notifications.md) | read | Retrieves a user's notifications from Stackoverflow. |
| [List User Unread Notifications](actions/user-unread-notifications.md) | read | Retrieves a user's unread notifications from Stackoverflow. |

### Post

| Action | Operation | Description |
| --- | --- | --- |
| [Get Posts](actions/get-posts.md) | read | Retrieves specific posts from Stackoverflow. |
| [List Posts](actions/list-posts.md) | read | Retrieves posts from Stackoverflow. |
| [List Posts By User](actions/posts-on-users.md) | read | Retrieves posts for specific users from Stackoverflow. |

### Privilege

| Action | Operation | Description |
| --- | --- | --- |
| [List Privileges](actions/list-privileges.md) | read | Retrieves site privileges from Stackoverflow. |
| [List User Privileges](actions/privileges-on-users.md) | read | Retrieves a user's privileges from Stackoverflow. |

### Question

| Action | Operation | Description |
| --- | --- | --- |
| [Advanced Search Questions](actions/advanced-search-questions.md) | read | Finds questions in Stackoverflow with advanced search. |
| [Create Question](actions/create-question.md) | create | Creates a new question in Stackoverflow. |
| [Create Question Flag](actions/create-question-flag.md) | create | Creates a flag for a question in Stackoverflow. |
| [Delete Question](actions/delete-question.md) | delete | Deletes an existing question from Stackoverflow. |
| [Downvote Question](actions/downvote-question.md) | update | Adds a downvote to a question in Stackoverflow. |
| [Edit Question](actions/edit-question.md) | update | Updates an existing question in Stackoverflow. |
| [Favorite Question](actions/favorite-question.md) | update | Adds a question to favorites in Stackoverflow. |
| [List Featured Questions By User](actions/featured-questions-on-users.md) | read | Retrieves featured questions for specific users from Stackoverflow. |
| [Get Questions](actions/get-questions.md) | read | Retrieves specific questions from Stackoverflow. |
| [List Featured Questions](actions/list-featured-questions.md) | read | Retrieves featured questions from Stackoverflow. |
| [List Linked Questions](actions/list-linked-questions.md) | read | Retrieves linked questions from Stackoverflow. |
| [List Questions](actions/list-questions.md) | read | Retrieves questions from Stackoverflow. |
| [List Related Questions](actions/list-related-questions.md) | read | Retrieves related questions from Stackoverflow. |
| [List Tag FAQs](actions/list-tag-faqs.md) | read | Retrieves tag FAQs from Stackoverflow. |
| [List Unanswered Questions](actions/list-unanswered-questions.md) | read | Retrieves questions without answers from Stackoverflow. |
| [List User Favorites](actions/list-user-favorites.md) | read | Retrieves favorite questions for specific users from Stackoverflow. |
| [List User Questions](actions/list-user-questions.md) | read | Retrieves questions for specific users from Stackoverflow. |
| [List No-Answer Questions By User](actions/no-answer-questions-on-users.md) | read | Retrieves questions without answers for specific users from Stackoverflow. |
| [List Questions By Answer](actions/questions-by-answer-ids.md) | read | Retrieves questions for specific answers from Stackoverflow. |
| [List Collective Questions](actions/questions-by-collective.md) | read | Retrieves questions for collectives from Stackoverflow. |
| [Search Questions](actions/search-questions.md) | read | Finds questions in Stackoverflow by search query. |
| [Find Similar Questions](actions/similar.md) | read | Finds similar questions in Stackoverflow. |
| [List Top Questions In Tags By User](actions/top-user-questions-in-tags.md) | read | Retrieves a user's top questions in tags from Stackoverflow. |
| [List Unaccepted Questions By User](actions/unaccepted-questions-on-users.md) | read | Retrieves unaccepted questions for specific users from Stackoverflow. |
| [List Unanswered Questions](actions/unanswered-questions.md) | read | Retrieves unanswered questions from Stackoverflow. |
| [List Unanswered Questions In My Tags](actions/unanswered-questions-my-tags.md) | read | Retrieves unanswered questions in your tags from Stackoverflow. |
| [List Unanswered Questions By User](actions/unanswered-questions-on-users.md) | read | Retrieves unanswered questions for specific users from Stackoverflow. |
| [Undo Question Downvote](actions/undo-downvote-question.md) | update | Removes a downvote from a question in Stackoverflow. |
| [Undo Favorite Question](actions/undo-favorite-question.md) | update | Removes a question from favorites in Stackoverflow. |
| [Undo Question Upvote](actions/undo-upvote-question.md) | update | Removes an upvote from a question in Stackoverflow. |
| [Upvote Question](actions/upvote-question.md) | update | Adds an upvote to a question in Stackoverflow. |

### Question Timeline

| Action | Operation | Description |
| --- | --- | --- |
| [List Question Timeline](actions/list-question-timeline.md) | read | Retrieves question timeline entries from Stackoverflow. |

### Rendered Answer

| Action | Operation | Description |
| --- | --- | --- |
| [Render Answer](actions/render-answer.md) | create | Renders an answer preview in Stackoverflow. |

### Rendered Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Render Comment](actions/render-comment.md) | create | Renders a comment preview in Stackoverflow. |

### Rendered Question

| Action | Operation | Description |
| --- | --- | --- |
| [Render Question](actions/render-question.md) | create | Renders a question preview in Stackoverflow. |

### Reputation

| Action | Operation | Description |
| --- | --- | --- |
| [List User Reputation](actions/list-user-reputation.md) | read | Retrieves reputation changes for specific users from Stackoverflow. |

### Reputation History

| Action | Operation | Description |
| --- | --- | --- |
| [List Full Reputation History](actions/full-reputation-history.md) | read | Retrieves a user's full reputation history from Stackoverflow. |
| [List User Reputation History](actions/list-user-reputation-history.md) | read | Retrieves reputation history for specific users from Stackoverflow. |

### Revision

| Action | Operation | Description |
| --- | --- | --- |
| [List Revisions By GUID](actions/revisions-by-guids.md) | read | Retrieves revisions by GUID from Stackoverflow. |
| [List Revisions By Post](actions/revisions-by-ids.md) | read | Retrieves revisions for specific posts from Stackoverflow. |

### Search Excerpt

| Action | Operation | Description |
| --- | --- | --- |
| [Search Question Excerpts](actions/search-question-excerpts.md) | read | Finds question excerpts in Stackoverflow by search query. |

### Site

| Action | Operation | Description |
| --- | --- | --- |
| [List Sites](actions/list-sites.md) | read | Retrieves Stack Exchange sites from Stackoverflow. |

### Suggested Edit

| Action | Operation | Description |
| --- | --- | --- |
| [Create Answer Suggested Edit](actions/create-answer-suggested-edit.md) | create | Creates a suggested edit for an answer in Stackoverflow. |
| [Create Question Suggested Edit](actions/create-question-suggested-edit.md) | create | Creates a suggested edit for a question in Stackoverflow. |
| [List Suggested Edits On Posts](actions/posts-on-suggested-edits.md) | read | Retrieves suggested edits for specific posts from Stackoverflow. |
| [List Suggested Edits](actions/suggested-edits.md) | read | Retrieves suggested edits from Stackoverflow. |
| [Get Suggested Edits](actions/suggested-edits-by-ids.md) | read | Retrieves specific suggested edits from Stackoverflow. |
| [List Suggested Edits By User](actions/suggested-edits-on-users.md) | read | Retrieves suggested edits for specific users from Stackoverflow. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tag Info](actions/get-tag-info.md) | read | Retrieves specific tag information from Stackoverflow. |
| [List Related Tags](actions/list-related-tags.md) | read | Retrieves related tags from Stackoverflow. |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from Stackoverflow. |
| [List Moderator-Only Tags](actions/moderator-only-tags.md) | read | Retrieves moderator-only tags from Stackoverflow. |
| [List Required Tags](actions/required-tags.md) | read | Retrieves required tags from Stackoverflow. |
| [List Collective Tags](actions/tags-by-collective.md) | read | Retrieves tags for collectives from Stackoverflow. |
| [List User Tags](actions/tags-on-users.md) | read | Retrieves tags for specific users from Stackoverflow. |

### Tag Preference

| Action | Operation | Description |
| --- | --- | --- |
| [Edit Tag Preferences](actions/edit-tag-prefs-on-user.md) | update | Updates a user's tag preferences in Stackoverflow. |
| [List Tag Preferences](actions/tag-prefs-on-user.md) | read | Retrieves a user's tag preferences from Stackoverflow. |

### Tag Score

| Action | Operation | Description |
| --- | --- | --- |
| [List Top Answerers For Tag](actions/list-top-answerers-for-tag.md) | read | Retrieves top answerers for a tag from Stackoverflow. |
| [List Top Askers For Tag](actions/list-top-askers-for-tag.md) | read | Retrieves top askers for a tag from Stackoverflow. |

### Tag Synonym

| Action | Operation | Description |
| --- | --- | --- |
| [List Tag Synonyms](actions/list-tag-synonyms.md) | read | Retrieves tag synonyms for specific tags from Stackoverflow. |
| [List Tag Synonyms](actions/tag-synonyms.md) | read | Retrieves tag synonyms from Stackoverflow. |

### Tag Wiki

| Action | Operation | Description |
| --- | --- | --- |
| [List Tag Wikis](actions/wikis-by-tags.md) | read | Retrieves tag wikis from Stackoverflow. |

### Top Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Top Answer Tags By User](actions/top-answer-tags-on-users.md) | read | Retrieves a user's top answer tags from Stackoverflow. |
| [List Top Question Tags By User](actions/top-question-tags-on-users.md) | read | Retrieves a user's top question tags from Stackoverflow. |
| [List Top Tags By User](actions/top-tags-on-users.md) | read | Retrieves a user's top tags from Stackoverflow. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Authenticated User](actions/get-authenticated-user.md) | read | Retrieves the authenticated user from Stackoverflow. |
| [Get Users](actions/get-users.md) | read | Retrieves specific users from Stackoverflow. |
| [List Associated Users](actions/list-associated-users.md) | read | Retrieves associated user accounts from Stackoverflow. |
| [List Elected Moderators](actions/list-elected-moderators.md) | read | Retrieves elected moderators from Stackoverflow. |
| [List Users](actions/list-users.md) | read | Retrieves users from Stackoverflow. |
| [List Moderators](actions/moderators.md) | read | Retrieves moderators from Stackoverflow. |
| [List Collective Users](actions/users-by-collective.md) | read | Retrieves users for collectives from Stackoverflow. |

### User Timeline

| Action | Operation | Description |
| --- | --- | --- |
| [List User Timeline](actions/list-user-timeline.md) | read | Retrieves timeline entries for specific users from Stackoverflow. |

