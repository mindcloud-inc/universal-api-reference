# <img src="https://images.mindcloud.co/apps/icons/net-explorer_1775659117820.png" alt="NetExplorer logo" width="28" height="28"> NetExplorer: Universal API

Secure cloud file storage and collaboration for NetExplorer tenants, including folders, files, shares, upload links, archives, locks, and trash workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/netExplorer/latest
- **Category:** Content & Files / Storage
- **Actions:** 240
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://netexplorer.fr
- **Vendor API docs:** https://api.netexplorer.fr/v3/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account](actions/get-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/netExplorer/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (240)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Update Account Picture](actions/create-account-picture.md) | create |  |
| [Reset Password](actions/create-reset-password.md) | create |  |
| [Delete Account Picture](actions/delete-account-picture.md) | delete |  |
| [Get Account](actions/get-account.md) | read |  |
| [Get Account Picture](actions/get-account-picture.md) | read |  |
| [Update Account](actions/update-account.md) | update |  |

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [List File Activity](actions/get-activity-file-by-file-id.md) | read |  |
| [List Folder Activity](actions/get-activity-folder-by-folder-id.md) | read |  |

### Admin

| Action | Operation | Description |
| --- | --- | --- |
| [Get Fzen](actions/get-fzen.md) | read |  |

### Alerts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Alert](actions/create-alert.md) | create |  |
| [Delete Alert](actions/delete-alert-by-alert-id.md) | delete |  |
| [Get Alert By Alert ID](actions/get-alert-by-alert-id.md) | read |  |
| [List Alerts](actions/get-alerts-by-folder-id.md) | read |  |
| [Update Alert](actions/update-alert-by-alert-id.md) | update |  |

### Annotations

| Action | Operation | Description |
| --- | --- | --- |
| [Create Annotation](actions/create-annotation.md) | create |  |
| [Delete Annotation](actions/delete-annotation-by-annotation-id.md) | delete |  |
| [Get Annotation By Annotation ID](actions/get-annotation-by-annotation-id.md) | read |  |
| [Get All](actions/get-annotations-all.md) | read |  |
| [List Annotations](actions/get-annotations-by-target-id-by-type.md) | read |  |
| [Update Annotation](actions/update-annotation-by-annotation-id.md) | update |  |
| [Update All](actions/update-annotations-all.md) | update |  |

### Archive

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-archive-folder.md) | create |  |
| [Delete File](actions/delete-archive-file-by-file-id.md) | delete |  |
| [Delete Folder](actions/delete-archive-folder-by-folder-id.md) | delete |  |
| [Get File](actions/get-archive-file-by-file-id.md) | read |  |
| [Get Folder](actions/get-archive-folder-by-folder-id.md) | read |  |
| [Update File](actions/update-archive-file-by-file-id.md) | update |  |
| [Unarchive File](actions/update-archive-file-by-file-id-unarchive.md) | update |  |
| [Update Folder](actions/update-archive-folder-by-folder-id.md) | update |  |
| [Unarchive Folder](actions/update-archive-folder-by-folder-id-unarchive.md) | update |  |
| [Archive File](actions/update-file-by-file-id-archive.md) | update |  |
| [Archive Folder](actions/update-folder-by-folder-id-archive.md) | update |  |

### Config

| Action | Operation | Description |
| --- | --- | --- |
| [Create Test](actions/create-config-smtp-test.md) | create |  |
| [Get Config](actions/get-config.md) | read |  |
| [Get Publicconfig](actions/get-publicconfig.md) | read |  |
| [Update Config](actions/update-config.md) | update |  |

### Delegates

| Action | Operation | Description |
| --- | --- | --- |
| [Create Delegate](actions/create-delegate.md) | create |  |
| [Delete Delegate](actions/delete-delegate-by-delegate-id.md) | delete |  |
| [Get Delegate By Delegate ID](actions/get-delegate-by-delegate-id.md) | read |  |
| [List Delegates](actions/get-delegates-by-group-id.md) | read |  |
| [Update Delegate](actions/update-delegate-by-delegate-id.md) | update |  |

### Emails

| Action | Operation | Description |
| --- | --- | --- |
| [Create Email](actions/create-email.md) | create |  |
| [Delete Email](actions/delete-email-by-email-id.md) | delete |  |
| [Get Email By Email ID](actions/get-email-by-email-id.md) | read |  |
| [List Emails](actions/get-emails.md) | read |  |
| [Update Email](actions/update-email-by-email-id.md) | update |  |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Create File](actions/create-file.md) | create |  |
| [Create Tus Upload](actions/create-file-tus.md) | create |  |
| [Upload File](actions/create-file-upload.md) | create |  |
| [Delete File](actions/delete-file-by-file-id.md) | delete |  |
| [Cancel File Upload](actions/delete-file-cancel.md) | delete |  |
| [Get Activity](actions/get-file-activity.md) | read |  |
| [Get File By File ID](actions/get-file-by-file-id.md) | read |  |
| [Download File By File ID](actions/get-file-by-file-id-download.md) | read |  |
| [Get File Info](actions/get-file-by-file-id-infos.md) | read |  |
| [Get File Timeline](actions/get-file-by-file-id-timeline.md) | read |  |
| [List File Versions](actions/get-file-by-file-id-versions.md) | read |  |
| [Download File](actions/get-file-download.md) | read |  |
| [Update File](actions/update-file-by-file-id.md) | update |  |
| [Update File Upload](actions/update-file-by-fileid-upload.md) | update |  |

### Folders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create |  |
| [Delete Folder](actions/delete-folder-by-folder-id.md) | delete |  |
| [Get Folder By Folder ID](actions/get-folder-by-folder-id.md) | read |  |
| [Get Folder Timeline](actions/get-folder-by-folder-id-timeline.md) | read |  |
| [List Folders](actions/get-folders.md) | read |  |
| [Update Folder](actions/update-folder-by-folder-id.md) | update |  |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create |  |
| [Delete Group](actions/delete-group-by-group-id.md) | delete |  |
| [Get Group By Group ID](actions/get-group-by-group-id.md) | read |  |
| [List Groups](actions/get-groups.md) | read |  |
| [Update Group](actions/update-group-by-group-id.md) | update |  |

### Identity

| Action | Operation | Description |
| --- | --- | --- |
| [Create Provider](actions/create-identity-provider.md) | create |  |
| [Create Sync](actions/create-identity-provider-by-id-sync.md) | create |  |
| [Create Test](actions/create-identity-provider-test.md) | create |  |
| [Delete Provider](actions/delete-identity-provider-by-id.md) | delete |  |
| [Get Provider](actions/get-identity-provider-by-id.md) | read |  |
| [Get Matching](actions/get-identity-provider-by-id-matching.md) | read |  |
| [Get Provider](actions/get-identity-providers.md) | read |  |
| [Update Provider](actions/update-identity-provider-by-id.md) | update |  |

### Invitations

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invite](actions/create-invite.md) | create |  |
| [Delete Invite](actions/delete-invite-by-invite-id.md) | delete |  |
| [Get User](actions/get-invite-users-by-folder-id.md) | read |  |
| [List Invites](actions/get-invites-by-folder-id.md) | read |  |
| [Update Invite](actions/update-invite-by-invitation-id.md) | update |  |

### Locks

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Lock](actions/delete-lock-by-file-id.md) | delete |  |
| [Get Lock By File ID](actions/get-lock-by-file-id.md) | read |  |
| [List Locks](actions/get-locks-by-folder-id.md) | read |  |
| [Update Lock](actions/update-lock-by-file-id.md) | update |  |

### Logs

| Action | Operation | Description |
| --- | --- | --- |
| [Get Log By Log ID](actions/get-log-by-log-id.md) | read |  |
| [List Logs](actions/get-logs.md) | read |  |

### Oauth2 Applications

| Action | Operation | Description |
| --- | --- | --- |
| [Create App](actions/create-oauth2-app.md) | create |  |
| [Reset App Secret](actions/create-oauth2-app-by-client-id-reset.md) | create |  |
| [Delete App](actions/delete-oauth2-app-by-client-id.md) | delete |  |
| [Revoke App](actions/delete-oauth2-app-by-token-revoke.md) | delete |  |
| [Revoke User](actions/delete-oauth2-user-by-token-revoke.md) | delete |  |
| [Get App](actions/get-oauth2-app-by-client-id.md) | read |  |
| [Get Icon](actions/get-oauth2-app-by-client-id-icon.md) | read |  |
| [Get Token](actions/get-oauth2-app-by-client-id-tokens.md) | read |  |
| [Get App](actions/get-oauth2-apps.md) | read |  |
| [Get Token](actions/get-oauth2-user-tokens.md) | read |  |
| [Update App](actions/update-oauth2-app-by-client-id.md) | update |  |

### Options

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Option](actions/delete-option-by-user-id.md) | delete |  |
| [Get Option By User ID](actions/get-option-by-user-id.md) | read |  |
| [Update Option](actions/update-option-by-user-id.md) | update |  |

### Preview

| Action | Operation | Description |
| --- | --- | --- |
| [Get Mixer By File ID](actions/get-mixer-by-file-id.md) | read |  |
| [Get Preview By File ID](actions/get-preview-by-file-id.md) | read |  |

### Rights

| Action | Operation | Description |
| --- | --- | --- |
| [Create Right](actions/create-right.md) | create |  |
| [Delete Right](actions/delete-right-by-right-id.md) | delete |  |
| [Get Right By Right ID](actions/get-right-by-right-id.md) | read |  |
| [List Rights](actions/get-rights-by-folder-id.md) | read |  |
| [Update Right](actions/update-right-by-right-id.md) | update |  |

### Roots

| Action | Operation | Description |
| --- | --- | --- |
| [Get Root By Type](actions/get-root-by-type.md) | read |  |
| [Get Portal Root](actions/get-root-portal-by-filter.md) | read |  |
| [List Roots](actions/get-roots.md) | read |  |

### Share Emails

| Action | Operation | Description |
| --- | --- | --- |
| [Create Email](actions/create-share-email.md) | create |  |
| [Delete Email](actions/delete-share-email-by-share-email-id.md) | delete |  |
| [Get Email](actions/get-share-email-by-share-email-id.md) | read |  |
| [Get Activity](actions/get-share-email-by-share-email-id-activity.md) | read |  |
| [Get Email](actions/get-shares-emails.md) | read |  |
| [Update Email](actions/update-share-email-by-share-email-id.md) | update |  |

### Sharelink Emails

| Action | Operation | Description |
| --- | --- | --- |
| [Create Email](actions/create-sharelink-email.md) | create |  |
| [Delete Email](actions/delete-sharelink-email-by-sharelink-email-id.md) | delete |  |
| [Get Email](actions/get-sharelink-email-by-sharelink-email-id.md) | read |  |
| [Get Email](actions/get-sharelinks-emails.md) | read |  |
| [Update Email](actions/update-sharelink-email-by-sharelink-id.md) | update |  |

### Sharelinks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sharelink](actions/create-sharelink.md) | create |  |
| [Create File](actions/create-sharelink-by-sharelink-id-file.md) | create |  |
| [Create Folder](actions/create-sharelink-by-sharelink-id-folder.md) | create |  |
| [Validate Sharelink Password](actions/create-sharelink-by-sharelink-id-passcheck.md) | create |  |
| [Validate Sharelink Password](actions/create-sharelink-key-by-sharelink-key-passcheck.md) | create |  |
| [Delete Sharelink](actions/delete-sharelink-by-sharelink-id.md) | delete |  |
| [Delete File](actions/delete-sharelink-by-sharelink-id-file-by-file-id.md) | delete |  |
| [Get Sharelink By Sharelink ID](actions/get-sharelink-by-sharelink-id.md) | read |  |
| [Download Sharelink By Sharelink Key](actions/get-sharelink-download-by-sharelink-key.md) | read |  |
| [Get Key](actions/get-sharelink-key-by-sharelink-key.md) | read |  |
| [List Sharelinks](actions/get-sharelinks.md) | read |  |
| [Update Sharelink](actions/update-sharelink-by-sharelink-id.md) | update |  |

### Shares

| Action | Operation | Description |
| --- | --- | --- |
| [Create Share](actions/create-share.md) | create |  |
| [Validate Sharelink Password](actions/create-share-key-by-share-key-passcheck.md) | create |  |
| [Send Share SMS](actions/create-share-key-by-share-key-sms.md) | create |  |
| [Create Share](actions/create-zip-token-share.md) | create |  |
| [Delete Share](actions/delete-share-by-share-id.md) | delete |  |
| [Get Share By Share ID](actions/get-share-by-share-id.md) | read |  |
| [Get Activity](actions/get-share-by-share-id-activity.md) | read |  |
| [Get Share Content](actions/get-share-content-by-share-key-folder-id.md) | read |  |
| [Get File](actions/get-share-download-file.md) | read |  |
| [Get Key](actions/get-share-key-by-share-key.md) | read |  |
| [List Shares](actions/get-shares.md) | read |  |
| [Get Share](actions/get-zip-share-by-share-key.md) | read |  |
| [Update Share](actions/update-share-by-share-id.md) | update |  |

### Signature

| Action | Operation | Description |
| --- | --- | --- |
| [Create Signature](actions/create-signatures.md) | create |  |
| [Create Activate](actions/create-signatures-by-signature-id-activate.md) | create |  |
| [Create Actor](actions/create-signatures-by-signature-id-actors.md) | create |  |
| [Create Remind](actions/create-signatures-by-signature-id-actors-by-actor-id-remind.md) | create |  |
| [Create Remind](actions/create-signatures-by-signature-id-actors-remind.md) | create |  |
| [Create Cancel](actions/create-signatures-by-signature-id-cancel.md) | create |  |
| [Create Field](actions/create-signatures-by-signature-id-documents-by-document-id-fields.md) | create |  |
| [Create Document](actions/create-signatures-by-signature-id-documents-by-file-id.md) | create |  |
| [Delete Signature](actions/delete-signatures-by-signature-id.md) | delete |  |
| [Delete Actor](actions/delete-signatures-by-signature-id-actors-by-actor-id.md) | delete |  |
| [Delete Document](actions/delete-signatures-by-signature-id-documents-by-document-id.md) | delete |  |
| [Delete Signature Field](actions/delete-signatures-by-signature-id-documents-by-document-id-fields-field-id.md) | delete |  |
| [List Signatures](actions/get-signatures.md) | read |  |
| [List Signatures](actions/get-signatures-by-signature-id.md) | read |  |
| [Get Activity](actions/get-signatures-by-signature-id-activities.md) | read |  |
| [Get Export](actions/get-signatures-by-signature-id-activities-export.md) | read |  |
| [Get Audit](actions/get-signatures-by-signature-id-actors-audit.md) | read |  |
| [Get Audit](actions/get-signatures-by-signature-id-actors-by-actor-id-audit.md) | read |  |
| [Get Signed](actions/get-signatures-by-signature-id-documents-by-document-id-signed.md) | read |  |
| [Get Signed](actions/get-signatures-by-signature-id-documents-signed.md) | read |  |
| [Get Export](actions/get-signatures-export.md) | read |  |
| [Get Received](actions/get-signatures-received.md) | read |  |
| [Get Export](actions/get-signatures-received-export.md) | read |  |
| [Update Signature](actions/update-signature-by-signature-id.md) | update |  |
| [Update Document](actions/update-signatures-by-signature-id-documents-by-document-id.md) | update |  |
| [Update Field](actions/update-signatures-by-signature-id-documents-by-document-id-fields-by-field-id.md) | update |  |

### Sync

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ischildof](actions/get-ischildof.md) | read |  |
| [Get Objectpath](actions/get-objectpath.md) | read |  |
| [Get Path](actions/get-path.md) | read |  |
| [List Quotas](actions/get-quotas.md) | read |  |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create |  |
| [Create Folder](actions/create-tag-by-folder-id-folder.md) | create |  |
| [Create Tag](actions/create-tag-by-tag-id-by-element-id-by-type.md) | create |  |
| [Create Category](actions/create-tag-category.md) | create |  |
| [Delete Tag](actions/delete-tag-by-tag-id.md) | delete |  |
| [Delete Tag](actions/delete-tag-by-tag-id-by-element-id-by-type.md) | delete |  |
| [Delete Category](actions/delete-tag-category-by-category-id.md) | delete |  |
| [Get Tag By Tag ID](actions/get-tag-by-tag-id.md) | read |  |
| [Get Category](actions/get-tag-categories.md) | read |  |
| [Get Attached](actions/get-tag-categories-attached-by-element-id-by-type.md) | read |  |
| [Get Category](actions/get-tag-categories-by-element-id-by-type.md) | read |  |
| [Get Category](actions/get-tag-category-by-category-id.md) | read |  |
| [Get Category](actions/get-tag-category-by-category-id-by-element-id-by-type.md) | read |  |
| [List Tags](actions/get-tags.md) | read |  |
| [Get Color](actions/get-tags-colors.md) | read |  |
| [Update Category](actions/update-tag-category-by-category-id.md) | update |  |

### Template Files

| Action | Operation | Description |
| --- | --- | --- |
| [Create File](actions/create-template-file.md) | create |  |
| [Copy Template File](actions/create-template-file-copy.md) | create |  |
| [Delete File](actions/delete-template-file-by-template-id.md) | delete |  |
| [List Template Files](actions/get-template-files-by-folder-id.md) | read |  |
| [Get Template Folder](actions/get-template-folder.md) | read |  |
| [Update File](actions/update-template-file-by-template-id.md) | update |  |

### Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Token Token](actions/create-token-file-by-file-id-by-type.md) | create |  |
| [Generate Token Token](actions/create-token-share-by-guid-by-type-by-key.md) | create |  |
| [Generate Share Download Token](actions/create-token-share-download-by-key.md) | create |  |
| [Generate Token Token](actions/create-token-sharelink-by-key-by-data-id-by-type.md) | create |  |
| [Generate Sharelink Download Token](actions/create-token-sharelink-by-key-download.md) | create |  |
| [Generate Token Token](actions/create-token-template-by-id-by-type.md) | create |  |

### Trash

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Trash](actions/delete-trash-by-trash-id.md) | delete |  |
| [Delete Trashe](actions/delete-trashes.md) | delete |  |
| [Get Trash By Trash ID](actions/get-trash-by-trash-id.md) | read |  |
| [List Trashes](actions/get-trashes.md) | read |  |
| [Update Trash](actions/update-trash-by-trash-id.md) | update |  |

### Upload Link Emails

| Action | Operation | Description |
| --- | --- | --- |
| [Create Email](actions/create-ulink-email.md) | create |  |
| [Delete Email](actions/delete-ulink-email-by-ulink-email-id.md) | delete |  |
| [Get Email](actions/get-ulink-email-by-ulink-email-id.md) | read |  |
| [Get Email](actions/get-ulinks-emails.md) | read |  |
| [Update Email](actions/update-ulink-email-by-ulink-email-id.md) | update |  |

### Upload Links

| Action | Operation | Description |
| --- | --- | --- |
| [Create Ulink](actions/create-ulink.md) | create |  |
| [Validate Sharelink Password](actions/create-ulink-key-by-ulink-key-passcheck.md) | create |  |
| [Send Upload Link SMS](actions/create-ulink-key-by-ulink-key-sms.md) | create |  |
| [Delete Ulink](actions/delete-ulink-by-ulink-id.md) | delete |  |
| [Get Ulink By Ulink ID](actions/get-ulink-by-ulink-id.md) | read |  |
| [Get Key](actions/get-ulink-key-by-ulink-key.md) | read |  |
| [List Ulinks](actions/get-ulinks.md) | read |  |
| [Update Ulink](actions/update-ulink-by-ulink-id.md) | update |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create |  |
| [Update User Picture](actions/create-user-by-user-id-picture.md) | create |  |
| [Delete User](actions/delete-user-by-user-id.md) | delete |  |
| [Delete User Picture](actions/delete-user-by-user-id-picture.md) | delete |  |
| [Get User By User ID](actions/get-user-by-user-id.md) | read |  |
| [Get User Picture](actions/get-user-by-user-id-picture.md) | read |  |
| [Get User Quota](actions/get-user-by-user-id-quota.md) | read |  |
| [List Users](actions/get-users.md) | read |  |
| [Update User](actions/update-user-by-user-id.md) | update |  |

### Workflow

| Action | Operation | Description |
| --- | --- | --- |
| [Create Instance](actions/create-workflow-instance.md) | create |  |
| [Delete Instance](actions/delete-workflow-instance-by-instance-id.md) | delete |  |
| [Get Instance](actions/get-workflow-instance-by-token.md) | read |  |
| [Get Instance](actions/get-workflow-instances.md) | read |  |

### Zip

| Action | Operation | Description |
| --- | --- | --- |
| [Get Zip](actions/get-zip.md) | read |  |

