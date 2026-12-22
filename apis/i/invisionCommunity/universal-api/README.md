# <img src="https://images.mindcloud.co/apps/icons/invision-community_1775589375544.png" alt="Invision Community logo" width="28" height="28"> Invision Community: Universal API

Manage members, forums, blogs, commerce, files, galleries, events, and other community resources in Invision Community.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/invisionCommunity/latest
- **Category:** Marketing / Social Media
- **Actions:** 116
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://invisioncommunity.com/
- **Vendor API docs:** https://invisioncommunity.com/developers/rest-api/index/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Community Info](actions/get-community-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/invisionCommunity/actions/get-community-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (116)

### Application

| Action | Operation | Description |
| --- | --- | --- |
| [Get Applications](actions/get-applications.md) | read |  |

### Assignment

| Action | Operation | Description |
| --- | --- | --- |
| [List Assignments](actions/list-assignments.md) | read |  |

### Blog

| Action | Operation | Description |
| --- | --- | --- |
| [Get Blog](actions/get-blog.md) | read |  |
| [List Blogs](actions/list-blogs.md) | read |  |

### Blog Category

| Action | Operation | Description |
| --- | --- | --- |
| [Get Blog Category](actions/get-blog-category.md) | read |  |
| [List Blog Categories](actions/list-blog-categories.md) | read |  |

### Blog Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Blog Comment](actions/get-blog-comment.md) | read |  |
| [List Blog Comments](actions/list-blog-comments.md) | read |  |
| [List Blog Entry Comments](actions/list-blog-entry-comments.md) | read |  |

### Blog Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Get Blog Entry](actions/get-blog-entry.md) | read |  |
| [List Blog Entries](actions/list-blog-entries.md) | read |  |

### Blog Entry Category

| Action | Operation | Description |
| --- | --- | --- |
| [Get Blog Entry Category](actions/get-blog-entry-category.md) | read |  |
| [List Blog Entry Categories](actions/list-blog-entry-categories.md) | read |  |

### Calendar

| Action | Operation | Description |
| --- | --- | --- |
| [Get Calendar](actions/get-calendar.md) | read |  |
| [List Calendars](actions/list-calendars.md) | read |  |

### Calendar Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Calendar Comment](actions/get-calendar-comment.md) | read |  |
| [List Calendar Comments](actions/list-calendar-comments.md) | read |  |

### Calendar Review

| Action | Operation | Description |
| --- | --- | --- |
| [Get Calendar Review](actions/get-calendar-review.md) | read |  |
| [List Calendar Reviews](actions/list-calendar-reviews.md) | read |  |

### Cloud Login Member

| Action | Operation | Description |
| --- | --- | --- |
| [Get Cloud Login Handler Member](actions/get-cloud-login-handler-member.md) | read |  |

### Club

| Action | Operation | Description |
| --- | --- | --- |
| [Get Club](actions/get-club.md) | read |  |
| [List Clubs](actions/list-clubs.md) | read |  |

### Club Content Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Club Content Types](actions/list-club-content-types.md) | read |  |

### Club Member

| Action | Operation | Description |
| --- | --- | --- |
| [Get Club Member](actions/get-club-member.md) | read |  |
| [List Club Members](actions/list-club-members.md) | read |  |

### Club Node

| Action | Operation | Description |
| --- | --- | --- |
| [List Club Nodes](actions/list-club-nodes.md) | read |  |

### Cms Category

| Action | Operation | Description |
| --- | --- | --- |
| [Get CMS Category](actions/get-cms-category.md) | read |  |
| [List CMS Categories](actions/list-cms-categories.md) | read |  |

### Cms Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Get CMS Comment](actions/get-cms-comment.md) | read |  |
| [List CMS Comments](actions/list-cms-comments.md) | read |  |

### Cms Database

| Action | Operation | Description |
| --- | --- | --- |
| [Get CMS Database](actions/get-cms-database.md) | read |  |
| [List CMS Databases](actions/list-cms-databases.md) | read |  |

### Cms Record

| Action | Operation | Description |
| --- | --- | --- |
| [Get CMS Record](actions/get-cms-record.md) | read |  |
| [List CMS Records](actions/list-cms-records.md) | read |  |

### Cms Record Comment

| Action | Operation | Description |
| --- | --- | --- |
| [List CMS Record Comments](actions/list-cms-record-comments.md) | read |  |

### Cms Record Review

| Action | Operation | Description |
| --- | --- | --- |
| [List CMS Record Reviews](actions/list-cms-record-reviews.md) | read |  |

### Cms Review

| Action | Operation | Description |
| --- | --- | --- |
| [Get CMS Review](actions/get-cms-review.md) | read |  |
| [List CMS Reviews](actions/list-cms-reviews.md) | read |  |

### Community

| Action | Operation | Description |
| --- | --- | --- |
| [Get Community Info](actions/get-community-info.md) | read |  |

### Content Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Content Items](actions/list-content-items.md) | read |  |

### Converter

| Action | Operation | Description |
| --- | --- | --- |
| [List Converters](actions/list-converters.md) | read |  |

### Course

| Action | Operation | Description |
| --- | --- | --- |
| [Get Course](actions/get-course.md) | read |  |
| [List Courses](actions/list-courses.md) | read |  |

### Download Category

| Action | Operation | Description |
| --- | --- | --- |
| [Get Download Category](actions/get-download-category.md) | read |  |
| [List Download Categories](actions/list-download-categories.md) | read |  |

### Download Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Download Comment](actions/get-download-comment.md) | read |  |
| [List Download Comments](actions/list-download-comments.md) | read |  |

### Download File

| Action | Operation | Description |
| --- | --- | --- |
| [Get Download File](actions/get-download-file.md) | read |  |
| [List Download Files](actions/list-download-files.md) | read |  |

### Download File Comment

| Action | Operation | Description |
| --- | --- | --- |
| [List Download File Comments](actions/list-download-file-comments.md) | read |  |

### Download File History

| Action | Operation | Description |
| --- | --- | --- |
| [List Download File History](actions/list-download-file-history.md) | read |  |

### Download File Review

| Action | Operation | Description |
| --- | --- | --- |
| [List Download File Reviews](actions/list-download-file-reviews.md) | read |  |

### Download Review

| Action | Operation | Description |
| --- | --- | --- |
| [Get Download Review](actions/get-download-review.md) | read |  |
| [List Download Reviews](actions/list-download-reviews.md) | read |  |

### Email Address

| Action | Operation | Description |
| --- | --- | --- |
| [Get My Email](actions/get-my-email.md) | read |  |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event](actions/get-event.md) | read |  |
| [List Events](actions/list-events.md) | read |  |

### Event Comment

| Action | Operation | Description |
| --- | --- | --- |
| [List Event Comments](actions/list-event-comments.md) | read |  |

### Event Review

| Action | Operation | Description |
| --- | --- | --- |
| [List Event Reviews](actions/list-event-reviews.md) | read |  |

### Event Rsvp

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event RSVP](actions/get-event-rsvp.md) | read |  |
| [List Event RSVPs](actions/list-event-rsvps.md) | read |  |

### Featured Content

| Action | Operation | Description |
| --- | --- | --- |
| [Get Featured Content](actions/get-featured-content.md) | read |  |
| [List Featured Content](actions/list-featured-content.md) | read |  |

### Forum

| Action | Operation | Description |
| --- | --- | --- |
| [Get Forum](actions/get-forum.md) | read |  |
| [List Forums](actions/list-forums.md) | read |  |

### Gallery Album

| Action | Operation | Description |
| --- | --- | --- |
| [Get Gallery Album](actions/get-gallery-album.md) | read |  |
| [List Gallery Albums](actions/list-gallery-albums.md) | read |  |

### Gallery Category

| Action | Operation | Description |
| --- | --- | --- |
| [Get Gallery Category](actions/get-gallery-category.md) | read |  |
| [List Gallery Categories](actions/list-gallery-categories.md) | read |  |

### Gallery Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Gallery Comment](actions/get-gallery-comment.md) | read |  |
| [List Gallery Comments](actions/list-gallery-comments.md) | read |  |

### Gallery Review

| Action | Operation | Description |
| --- | --- | --- |
| [Get Gallery Review](actions/get-gallery-review.md) | read |  |
| [List Gallery Reviews](actions/list-gallery-reviews.md) | read |  |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get Group](actions/get-group.md) | read |  |
| [List Groups](actions/list-groups.md) | read |  |

### Image

| Action | Operation | Description |
| --- | --- | --- |
| [Get Image](actions/get-image.md) | read |  |
| [List Images](actions/list-images.md) | read |  |

### Image Comment

| Action | Operation | Description |
| --- | --- | --- |
| [List Image Comments](actions/list-image-comments.md) | read |  |

### Image Review

| Action | Operation | Description |
| --- | --- | --- |
| [List Image Reviews](actions/list-image-reviews.md) | read |  |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Get Invoice](actions/get-invoice.md) | read |  |
| [List Invoices](actions/list-invoices.md) | read |  |

### License Key

| Action | Operation | Description |
| --- | --- | --- |
| [Get License Key](actions/get-license-key.md) | read |  |

### Member

| Action | Operation | Description |
| --- | --- | --- |
| [Get Member](actions/get-member.md) | read |  |
| [List Members](actions/list-members.md) | read |  |

### Member Follow

| Action | Operation | Description |
| --- | --- | --- |
| [Get Member Follow](actions/get-member-follow.md) | read |  |
| [List Member Follows](actions/list-member-follows.md) | read |  |

### Member Message

| Action | Operation | Description |
| --- | --- | --- |
| [List Member Messages](actions/list-member-messages.md) | read |  |

### Member Notification

| Action | Operation | Description |
| --- | --- | --- |
| [List Member Notifications](actions/list-member-notifications.md) | read |  |

### Member Warning

| Action | Operation | Description |
| --- | --- | --- |
| [Get Member Warning](actions/get-member-warning.md) | read |  |
| [List Member Warnings](actions/list-member-warnings.md) | read |  |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Get Message](actions/get-message.md) | read |  |
| [List Messages](actions/list-messages.md) | read |  |

### Message Reply

| Action | Operation | Description |
| --- | --- | --- |
| [Get Message Reply](actions/get-message-reply.md) | read |  |
| [List Message Replies](actions/list-message-replies.md) | read |  |

### Post

| Action | Operation | Description |
| --- | --- | --- |
| [Get Post](actions/get-post.md) | read |  |
| [List Posts](actions/list-posts.md) | read |  |

### Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get My Profile](actions/get-my-profile.md) | read |  |

### Purchase

| Action | Operation | Description |
| --- | --- | --- |
| [Get Purchase](actions/get-purchase.md) | read |  |
| [List Purchases](actions/list-purchases.md) | read |  |

### Search Content Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Search Content Types](actions/list-search-content-types.md) | read |  |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Content](actions/search-content.md) | read |  |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tag](actions/get-tag.md) | read |  |
| [List Tags](actions/list-tags.md) | read |  |

### Topic

| Action | Operation | Description |
| --- | --- | --- |
| [Get Topic](actions/get-topic.md) | read |  |
| [List Topics](actions/list-topics.md) | read |  |

### Topic Post

| Action | Operation | Description |
| --- | --- | --- |
| [List Topic Posts](actions/list-topic-posts.md) | read |  |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transaction](actions/get-transaction.md) | read |  |
| [List Transactions](actions/list-transactions.md) | read |  |

### Venue

| Action | Operation | Description |
| --- | --- | --- |
| [Get Venue](actions/get-venue.md) | read |  |
| [List Venues](actions/list-venues.md) | read |  |

### Warn Reason

| Action | Operation | Description |
| --- | --- | --- |
| [Get Warn Reason](actions/get-warn-reason.md) | read |  |
| [List Warn Reasons](actions/list-warn-reasons.md) | read |  |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Get Webhook](actions/get-webhook.md) | read |  |
| [List Webhooks](actions/list-webhooks.md) | read |  |

### Withdrawal

| Action | Operation | Description |
| --- | --- | --- |
| [Get Withdrawal](actions/get-withdrawal.md) | read |  |
| [List Withdrawals](actions/list-withdrawals.md) | read |  |

