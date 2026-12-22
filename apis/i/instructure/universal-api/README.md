# <img src="https://images.mindcloud.co/apps/icons/instructure-canvas-icon_1775484647287.png" alt="Instructure logo" width="28" height="28"> Instructure: Universal API

Canvas LMS by Instructure. Access users, courses, assignments, modules, pages, files, enrollments, calendar events, announcements, and discussion topics through the Canvas REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/instructure/latest
- **Category:** Human Resources / Learning (LMS)
- **Actions:** 115
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.instructure.com/canvas
- **Vendor API docs:** https://developerdocs.instructure.com/services/canvas

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instructure/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (115)

### Activity Stream Item

| Action | Operation | Description |
| --- | --- | --- |
| [Hide All Stream Items](actions/hide-all-stream-items.md) | delete | Hides all stream items in Instructure Canvas. |
| [List Activity Stream](actions/list-activity-stream.md) | read | Retrieves the activity stream from Instructure Canvas. |

### Activity Stream Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Get Activity Stream Summary](actions/get-activity-stream-summary.md) | read | Retrieves the activity stream summary from Instructure Canvas. |

### Announcement

| Action | Operation | Description |
| --- | --- | --- |
| [List Announcements](actions/list-announcements.md) | read | Retrieves announcements from Instructure Canvas. |

### Assignment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Assignment](actions/create-assignment.md) | create | Creates a new assignment in Instructure Canvas. |
| [Delete Assignment](actions/delete-assignment.md) | delete | Deletes an assignment from Instructure Canvas. |
| [Get Assignment](actions/get-assignment.md) | read | Retrieves an assignment from Instructure Canvas. |
| [List Assignments](actions/list-assignments.md) | read | Retrieves assignments from Instructure Canvas. |
| [Update Assignment](actions/update-assignment.md) | update | Updates an existing assignment in Instructure Canvas. |

### Bookmark

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bookmark](actions/create-bookmark.md) | create | Creates a new bookmark in Instructure Canvas. |
| [Delete Bookmark](actions/delete-bookmark.md) | delete | Deletes a bookmark from Instructure Canvas. |
| [Get Bookmark](actions/get-bookmark.md) | read | Retrieves a bookmark from Instructure Canvas. |
| [List Bookmarks](actions/list-bookmarks.md) | read | Retrieves bookmarks from Instructure Canvas. |
| [Update Bookmark](actions/update-bookmark.md) | update | Updates an existing bookmark in Instructure Canvas. |

### Calendar Event

| Action | Operation | Description |
| --- | --- | --- |
| [Create Calendar Event](actions/create-calendar-event.md) | create | Creates a new calendar event in Instructure Canvas. |
| [Delete Calendar Event](actions/delete-calendar-event.md) | delete | Deletes a calendar event from Instructure Canvas. |
| [Get Calendar Event](actions/get-calendar-event.md) | read | Retrieves a calendar event from Instructure Canvas. |
| [List Calendar Events](actions/list-calendar-events.md) | read | Retrieves calendar events from Instructure Canvas. |
| [Update Calendar Event](actions/update-calendar-event.md) | update | Updates an existing calendar event in Instructure Canvas. |

### Communication Channel

| Action | Operation | Description |
| --- | --- | --- |
| [List Communication Channels](actions/list-communication-channels.md) | read | Retrieves communication channels from Instructure Canvas. |

### Content Share

| Action | Operation | Description |
| --- | --- | --- |
| [List Received Content Shares](actions/list-received-content-shares.md) | read | Retrieves received content shares from Instructure Canvas. |
| [List Sent Content Shares](actions/list-sent-content-shares.md) | read | Retrieves sent content shares from Instructure Canvas. |

### Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [List Conversations](actions/list-conversations.md) | read | Retrieves conversations from Instructure Canvas. |
| [Mark All Conversations As Read](actions/mark-all-conversations-as-read.md) | update | Marks all conversations as read in Instructure Canvas. |

### Conversation Batch

| Action | Operation | Description |
| --- | --- | --- |
| [Get Conversation Batches](actions/get-conversation-batches.md) | read | Retrieves conversation batches from Instructure Canvas. |

### Course

| Action | Operation | Description |
| --- | --- | --- |
| [Get Course](actions/get-course.md) | read | Retrieves a course from Instructure Canvas. |
| [List Courses](actions/list-courses.md) | read | Retrieves courses from Instructure Canvas. |

### Course Nickname

| Action | Operation | Description |
| --- | --- | --- |
| [Clear Course Nicknames](actions/clear-course-nicknames.md) | delete | Clears course nicknames from Instructure Canvas. |
| [List Course Nicknames](actions/list-course-nicknames.md) | read | Retrieves course nicknames from Instructure Canvas. |

### Dashboard Position

| Action | Operation | Description |
| --- | --- | --- |
| [Get Dashboard Positions](actions/get-dashboard-positions.md) | read | Retrieves dashboard positions from Instructure Canvas. |

### Discussion Topic

| Action | Operation | Description |
| --- | --- | --- |
| [Create Discussion Topic](actions/create-discussion-topic.md) | create | Creates a new discussion topic in Instructure Canvas. |
| [Delete Discussion Topic](actions/delete-discussion-topic.md) | delete | Deletes a discussion topic from Instructure Canvas. |
| [Get Discussion Topic](actions/get-discussion-topic.md) | read | Retrieves a discussion topic from Instructure Canvas. |
| [List Discussion Topics](actions/list-discussion-topics.md) | read | Retrieves discussion topics from Instructure Canvas. |
| [Update Discussion Topic](actions/update-discussion-topic.md) | update | Updates an existing discussion topic in Instructure Canvas. |

### Enrollment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Enrollment](actions/get-enrollment.md) | read | Retrieves an enrollment from Instructure Canvas. |
| [List Course Enrollments](actions/list-course-enrollments.md) | read | Retrieves course enrollments from Instructure Canvas. |

### Favorite

| Action | Operation | Description |
| --- | --- | --- |
| [Add Course To Favorites](actions/add-course-to-favorites.md) | create | Adds a course to favorites in Instructure Canvas. |
| [Add Group To Favorites](actions/add-group-to-favorites.md) | create | Adds a group to favorites in Instructure Canvas. |
| [Remove Course From Favorites](actions/remove-course-from-favorites.md) | delete | Removes a course from favorites in Instructure Canvas. |
| [Remove Group From Favorites](actions/remove-group-from-favorites.md) | delete | Removes a group from favorites in Instructure Canvas. |
| [Reset Course Favorites](actions/reset-course-favorites.md) | delete | Resets course favorites in Instructure Canvas. |
| [Reset Group Favorites](actions/reset-group-favorites.md) | delete | Resets group favorites in Instructure Canvas. |

### Favorite Course

| Action | Operation | Description |
| --- | --- | --- |
| [List Favorite Courses](actions/list-favorite-courses.md) | read | Retrieves favorite courses from Instructure Canvas. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Get File](actions/get-file.md) | read | Retrieves a file from Instructure Canvas. |
| [List Folder Files](actions/list-folder-files.md) | read | Retrieves files in a folder from Instructure Canvas. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Delete File](actions/delete-file.md) | delete | Deletes a file from Instructure Canvas. |
| [List User Files](actions/list-user-files.md) | read | Retrieves user files from Instructure Canvas. |
| [Update File](actions/update-file.md) | update | Updates a file in Instructure Canvas. |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create | Creates a new folder in Instructure Canvas. |
| [Delete Folder](actions/delete-folder.md) | delete | Deletes a folder from Instructure Canvas. |
| [Get Folder](actions/get-folder.md) | read | Retrieves a folder from Instructure Canvas. |
| [List User Folders](actions/list-user-folders.md) | read | Retrieves user folders from Instructure Canvas. |
| [Update Folder](actions/update-folder.md) | update | Updates an existing folder in Instructure Canvas. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [List Favorite Groups](actions/list-favorite-groups.md) | read | Retrieves favorite groups from Instructure Canvas. |
| [List User Groups](actions/list-user-groups.md) | read | Retrieves user groups from Instructure Canvas. |

### Missing Submission

| Action | Operation | Description |
| --- | --- | --- |
| [List Missing Submissions](actions/list-missing-submissions.md) | read | Retrieves missing submissions from Instructure Canvas. |

### Module

| Action | Operation | Description |
| --- | --- | --- |
| [Get Module](actions/get-module.md) | read | Retrieves a module from Instructure Canvas. |
| [List Modules](actions/list-modules.md) | read | Retrieves modules from Instructure Canvas. |

### Module Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Module Items](actions/list-module-items.md) | read | Retrieves module items from Instructure Canvas. |

### Notification Preference

| Action | Operation | Description |
| --- | --- | --- |
| [Get Notification Preference](actions/get-notification-preference.md) | read | Retrieves a notification preference from Instructure Canvas. |
| [List Notification Preferences](actions/list-notification-preferences.md) | read | Retrieves notification preferences from Instructure Canvas. |
| [Update Multiple Notification Preferences](actions/update-multiple-notification-preferences.md) | update | Updates multiple notification preferences in Instructure Canvas. |
| [Update Notification Preference](actions/update-notification-preference.md) | update | Updates a notification preference in Instructure Canvas. |

### Notification Preference Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Notification Preference Categories](actions/list-notification-preference-categories.md) | read | Retrieves notification preference categories from Instructure Canvas. |
| [Update Notification Preferences By Category](actions/update-notification-preferences-by-category.md) | update | Updates notification preferences by category in Instructure Canvas. |

### Page

| Action | Operation | Description |
| --- | --- | --- |
| [Create Page](actions/create-page.md) | create | Creates a new page in Instructure Canvas. |
| [Delete Page](actions/delete-page.md) | delete | Deletes a page from Instructure Canvas. |
| [Get Page](actions/get-page.md) | read | Retrieves a page from Instructure Canvas. |
| [List Pages](actions/list-pages.md) | read | Retrieves pages from Instructure Canvas. |
| [Update Page](actions/update-page.md) | update | Updates an existing page in Instructure Canvas. |

### Page View

| Action | Operation | Description |
| --- | --- | --- |
| [List Page Views](actions/list-page-views.md) | read | Retrieves page views from Instructure Canvas. |

### Planner Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Planner Items](actions/list-planner-items.md) | read | Retrieves planner items from Instructure Canvas. |

### Planner Note

| Action | Operation | Description |
| --- | --- | --- |
| [Create Planner Note](actions/create-planner-note.md) | create | Creates a new planner note in Instructure Canvas. |
| [Delete Planner Note](actions/delete-planner-note.md) | delete | Deletes a planner note from Instructure Canvas. |
| [Get Planner Note](actions/get-planner-note.md) | read | Retrieves a planner note from Instructure Canvas. |
| [List Planner Notes](actions/list-planner-notes.md) | read | Retrieves planner notes from Instructure Canvas. |
| [Update Planner Note](actions/update-planner-note.md) | update | Updates an existing planner note in Instructure Canvas. |

### Planner Override

| Action | Operation | Description |
| --- | --- | --- |
| [Create Planner Override](actions/create-planner-override.md) | create | Creates a new planner override in Instructure Canvas. |
| [Delete Planner Override](actions/delete-planner-override.md) | delete | Deletes a planner override from Instructure Canvas. |
| [Get Planner Override](actions/get-planner-override.md) | read | Retrieves a planner override from Instructure Canvas. |
| [List Planner Overrides](actions/list-planner-overrides.md) | read | Retrieves planner overrides from Instructure Canvas. |
| [Update Planner Override](actions/update-planner-override.md) | update | Updates an existing planner override in Instructure Canvas. |

### Todo Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Todo Items](actions/list-todo-items.md) | read | Retrieves todo items from Instructure Canvas. |

### Todo Item Count

| Action | Operation | Description |
| --- | --- | --- |
| [Get Todo Item Count](actions/get-todo-item-count.md) | read | Retrieves the todo item count from Instructure Canvas. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Course Section](actions/create-course-section.md) | create | Creates a new course section in Instructure Canvas. |
| [Delete Section](actions/delete-section.md) | delete | Deletes a section from Instructure Canvas. |
| [Get Course Nickname](actions/get-course-nickname.md) | read | Retrieves a course nickname from Instructure Canvas. |
| [Get Custom Color](actions/get-custom-color.md) | read | Retrieves a custom color from Instructure Canvas. |
| [Get File Public Preview URL](actions/get-file-public-preview-url.md) | read | Retrieves a file public preview URL from Instructure Canvas. |
| [Get Graded Submissions](actions/get-graded-submissions.md) | read | Retrieves graded submissions from Instructure Canvas. |
| [Get Page Views Query Status](actions/get-page-views-query-status.md) | read | Retrieves page views query status from Instructure Canvas. |
| [Get Section](actions/get-section.md) | read | Retrieves a section from Instructure Canvas. |
| [Get User Settings](actions/get-user-settings.md) | read | Retrieves user settings from Instructure Canvas. |
| [Hide Stream Item](actions/hide-stream-item.md) | delete | Hides a stream item in Instructure Canvas. |
| [Initiate Page Views Query](actions/initiate-page-views-query.md) | create | Initiates a page views query in Instructure Canvas. |
| [Initiate User File Upload](actions/initiate-user-file-upload.md) | create | Initiates a user file upload in Instructure Canvas. |
| [List Avatar Options](actions/list-avatar-options.md) | read | Retrieves avatar options from Instructure Canvas. |
| [List Course Sections](actions/list-course-sections.md) | read | Retrieves course sections from Instructure Canvas. |
| [Remove Course Nickname](actions/remove-course-nickname.md) | delete | Deletes a course nickname from Instructure Canvas. |
| [Set Course Nickname](actions/set-course-nickname.md) | update | Sets a course nickname in Instructure Canvas. |
| [Update Custom Color](actions/update-custom-color.md) | update | Updates a custom color in Instructure Canvas. |
| [Update Dashboard Positions](actions/update-dashboard-positions.md) | update | Updates dashboard positions in Instructure Canvas. |
| [Update Files UI Version Preference](actions/update-files-ui-version-preference.md) | update | Updates the Files UI version preference in Instructure Canvas. |
| [Update Section](actions/update-section.md) | update | Updates an existing section in Instructure Canvas. |
| [Update Text Editor Preference](actions/update-text-editor-preference.md) | update | Updates the text editor preference in Instructure Canvas. |
| [Update User Settings](actions/update-user-settings.md) | update | Updates user settings in Instructure Canvas. |

### Unread Content Share Count

| Action | Operation | Description |
| --- | --- | --- |
| [Get Unread Content Share Count](actions/get-unread-content-share-count.md) | read | Retrieves unread content share count from Instructure Canvas. |

### Unread Conversation Count

| Action | Operation | Description |
| --- | --- | --- |
| [Get Unread Conversation Count](actions/get-unread-conversation-count.md) | read | Retrieves unread conversation count from Instructure Canvas. |

### Upcoming Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Upcoming Events](actions/list-upcoming-events.md) | read | Retrieves upcoming events from Instructure Canvas. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Instructure Canvas. |
| [List Linked Observees](actions/list-linked-observees.md) | read | Retrieves linked observees from Instructure Canvas. |
| [List Linked Observers](actions/list-linked-observers.md) | read | Retrieves linked observers from Instructure Canvas. |

### User Colors

| Action | Operation | Description |
| --- | --- | --- |
| [Get Custom Colors](actions/get-custom-colors.md) | read | Retrieves custom colors from Instructure Canvas. |

### User Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User Profile](actions/get-current-user-profile.md) | read | Retrieves the current user profile from Instructure Canvas. |

