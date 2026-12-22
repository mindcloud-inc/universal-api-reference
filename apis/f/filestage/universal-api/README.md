# <img src="https://images.mindcloud.co/apps/icons/filestage_1774469900442.png" alt="Filestage logo" width="28" height="28"> Filestage: Universal API

Review and approval workspace for managing Filestage projects, files, reviewer groups, reviews, and comments.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/filestage/latest
- **Category:** Productivity / Project Management
- **Actions:** 81
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://filestage.io
- **Vendor API docs:** https://developers.filestage.io/docs/api/a3dwkuuqd37h7-welcome-to-our-api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/filestage/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (81)

### Collaborator

| Action | Operation | Description |
| --- | --- | --- |
| [Remove Collaborator](actions/remove-collaborator.md) | delete | Deletes a collaborator from a Filestage project. |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Copy Comments Between Versions or Reviews](actions/copy-comments-between-versions-or-reviews.md) | create | Copies comments between Filestage versions or reviews. |
| [Create Comment Reply](actions/create-comment-reply.md) | create | Creates a reply to a Filestage comment. |
| [Create Review Comment](actions/create-review-comment.md) | create | Creates a review comment in Filestage. |
| [Get Comment](actions/get-comment.md) | read | Retrieves a comment from Filestage by ID. |
| [List Comments by Review](actions/list-comments-by-review.md) | read | Retrieves comments from a Filestage review. |
| [Pin or Unpin a Comment](actions/pin-or-unpin-a-comment.md) | update | Pins or unpins a comment in Filestage. |
| [Remove Comment](actions/remove-comment.md) | delete | Deletes a comment from Filestage. |
| [Update Comment](actions/update-comment.md) | update | Updates a comment in Filestage. |
| [Update Comment Resolution](actions/update-comment-resolution.md) | update | Updates the resolution status of a Filestage comment. |

### Comment Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Download Comment Attachment](actions/download-comment-attachment.md) | read | Downloads a Filestage comment attachment. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Get File by ID](actions/get-file-by-id.md) | read | Retrieves a file from Filestage by ID. |
| [Import Website](actions/import-website.md) | create | Creates a website file in Filestage from a URL. |
| [List Files by Parameters](actions/list-files-by-parameters.md) | read | Finds Filestage files by external ID or form answer. |
| [List Files by Project](actions/list-files-by-project.md) | read | Retrieves files from a Filestage project. |
| [List Files in Section](actions/list-files-in-section.md) | read | Retrieves files from a Filestage section. |
| [Move File to a Section](actions/move-file-to-a-section.md) | update | Moves a Filestage file to a section. |
| [Remove File](actions/remove-file.md) | delete | Deletes a file from Filestage by ID. |
| [Remove File by External ID](actions/remove-file-by-external-id.md) | delete | Deletes a Filestage file by external ID. |
| [Upload File](actions/upload-file.md) | create | Creates a new file in Filestage from a URL. |

### File Upload

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Presigned Upload URL](actions/generate-presigned-upload-url.md) | create | Creates a presigned upload URL in Filestage. |

### File Version

| Action | Operation | Description |
| --- | --- | --- |
| [Download File Version](actions/download-file-version.md) | read | Downloads a file version from Filestage. |
| [Get File URL](actions/get-file-url.md) | read | Retrieves a file URL from Filestage by version. |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create | Creates a new folder in Filestage. |
| [Get Folder by ID](actions/get-folder-by-id.md) | read | Retrieves a folder from Filestage by ID. |
| [List Folders](actions/list-folders.md) | read | Retrieves folders from Filestage. |

### Mention Suggestion

| Action | Operation | Description |
| --- | --- | --- |
| [List Mention Suggestions](actions/list-mention-suggestions.md) | read | Retrieves mention suggestions from Filestage. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Add Collaborators to Project](actions/add-collaborators-to-project.md) | create | Adds collaborators to a Filestage project. |
| [Archive or Unarchive Project by ID](actions/archive-or-unarchive-project-by-id.md) | update | Archives or unarchives a Filestage project by ID. |
| [Create Project](actions/create-project.md) | create | Creates a new project in Filestage. |
| [Get Project by ID](actions/get-project-by-id.md) | read | Retrieves a project from Filestage by ID. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Filestage. |
| [Move Project to a Folder](actions/move-project-to-a-folder.md) | update | Moves a Filestage project to a folder. |
| [Remove Project by ID](actions/remove-project-by-id.md) | delete | Deletes a project from Filestage by ID. |
| [Rename Project by ID](actions/rename-project-by-id.md) | update | Updates a Filestage project name by ID. |

### Project Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create New Project Template](actions/create-new-project-template.md) | create | Creates a new project template in Filestage. |
| [List Project Templates](actions/list-project-templates.md) | read | Retrieves project templates from Filestage. |
| [Remove Project Template](actions/remove-project-template.md) | delete | Deletes a project template from Filestage. |
| [Rename Project Template](actions/rename-project-template.md) | update | Updates a project template name in Filestage. |

### Review

| Action | Operation | Description |
| --- | --- | --- |
| [Approve a Version](actions/approve-a-version.md) | create | Approves a Filestage review version. |
| [Approve a Version With Changes](actions/approve-a-version-with-changes.md) | create | Approves a Filestage review version with changes. |
| [Get Review by ID](actions/get-review-by-id.md) | read | Retrieves a review from Filestage by ID. |
| [List File Reviews](actions/list-file-reviews.md) | read | Retrieves reviews for a Filestage file. |
| [List File Reviews by Parameters](actions/list-file-reviews-by-parameters.md) | read | Finds Filestage file reviews by parameter. |
| [List Reviews for a Reviewer Group](actions/list-reviews-for-a-reviewer-group.md) | read | Retrieves reviews for a Filestage reviewer group. |
| [Reject a Version](actions/reject-a-version.md) | create | Rejects a Filestage review version. |
| [Request Changes](actions/request-changes.md) | create | Requests changes for a Filestage review version. |
| [Set Review Due Date](actions/set-review-due-date.md) | update | Sets a due date for a Filestage review. |
| [Start a Review](actions/start-a-review.md) | create | Starts a review in Filestage. |
| [Undo Review Decision](actions/undo-review-decision.md) | delete | Deletes a review decision from Filestage. |
| [Update Review Status](actions/update-review-status.md) | update | Updates a review status in Filestage. |

### Review Decision

| Action | Operation | Description |
| --- | --- | --- |
| [Submit a Review Decision](actions/submit-a-review-decision.md) | create | Submits a review decision in Filestage. |

### Review Decision Count

| Action | Operation | Description |
| --- | --- | --- |
| [Get Review Decision Count](actions/get-review-decision-count.md) | read | Retrieves review decision counts from a Filestage section. |

### Review Report

| Action | Operation | Description |
| --- | --- | --- |
| [Download Review Report of File](actions/download-review-report-of-file.md) | read | Downloads a review report for a Filestage file. |
| [Download Review Report of Review](actions/download-review-report-of-review.md) | read | Downloads a review report for a Filestage review. |

### Reviewer Group

| Action | Operation | Description |
| --- | --- | --- |
| [Add Reviewer Group to Project](actions/add-reviewer-group-to-project.md) | create | Creates a reviewer group in a Filestage project. |
| [Add Reviewer Group to Project Template](actions/add-reviewer-group-to-project-template.md) | create | Creates a reviewer group in a Filestage project template. |
| [Add Reviewers to Reviewer Group](actions/add-reviewers-to-reviewer-group.md) | create | Adds reviewers to a Filestage reviewer group. |
| [Get Reviewer Group by ID](actions/get-reviewer-group-by-id.md) | read | Retrieves a reviewer group from Filestage by ID. |
| [List Reviewer Groups by Project](actions/list-reviewer-groups-by-project.md) | read | Retrieves reviewer groups from a Filestage project. |
| [Remove Reviewer Group](actions/remove-reviewer-group.md) | delete | Deletes a reviewer group from Filestage. |
| [Remove Reviewers from Reviewer Group](actions/remove-reviewers-from-reviewer-group.md) | delete | Deletes reviewers from a Filestage reviewer group. |
| [Rename Reviewer Group](actions/rename-reviewer-group.md) | update | Updates a reviewer group name in Filestage. |
| [Update Reviewer Group Settings](actions/update-reviewer-group-settings.md) | update | Updates settings for a Filestage reviewer group. |

### Section

| Action | Operation | Description |
| --- | --- | --- |
| [Add New Section](actions/add-new-section.md) | create | Creates a new section in a Filestage project. |
| [Add Section to Project Template](actions/add-section-to-project-template.md) | create | Creates a section in a Filestage project template. |
| [Move Section](actions/move-section.md) | update | Moves a section to a new position in Filestage. |
| [Remove Section](actions/remove-section.md) | delete | Deletes a section from a Filestage project. |
| [Rename Section](actions/rename-section.md) | update | Updates a section name in Filestage. |

### Team Member

| Action | Operation | Description |
| --- | --- | --- |
| [Invite Team Member](actions/invite-team-member.md) | create | Creates a new team member invitation in Filestage. |
| [Invite Team Members](actions/invite-team-members.md) | create | Creates team member invitations in Filestage. |
| [List Team Members](actions/list-team-members.md) | read | Retrieves team members from Filestage. |
| [Remove Team Member by Email or IdP ID](actions/remove-team-member-by-email-or-idp-id.md) | delete | Deletes a Filestage team member by email or IdP ID. |
| [Remove Team Member by Member ID](actions/remove-team-member-by-member-id.md) | delete | Deletes a Filestage team member by member ID. |
| [Update Role of Team Member](actions/update-role-of-team-member.md) | update | Updates a team member role in Filestage. |
| [Update Team Member](actions/update-team-member.md) | update | Updates a team member in Filestage. |

### Team Role

| Action | Operation | Description |
| --- | --- | --- |
| [List Team Roles](actions/list-team-roles.md) | read | Retrieves team roles from Filestage. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Add New Webhook](actions/add-new-webhook.md) | create | Creates a new webhook in Filestage. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from Filestage. |
| [Remove Webhook by ID](actions/remove-webhook-by-id.md) | delete | Deletes a webhook from Filestage by ID. |
| [Update Webhook by ID](actions/update-webhook-by-id.md) | update | Updates a webhook in Filestage by ID. |

