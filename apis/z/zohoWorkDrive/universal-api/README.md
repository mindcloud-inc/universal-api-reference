# <img src="https://images.mindcloud.co/apps/icons/zoho-workdrive_1775233260584.png" alt="Zoho WorkDrive logo" width="28" height="28"> Zoho WorkDrive: Universal API

Browse files, search folders, and manage team folders

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zohoWorkDrive/latest
- **Category:** Content & Files / Storage
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.zoho.com/workdrive/
- **Vendor API docs:** https://workdrive.zoho.com/apidocs/v1

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Info](actions/get-user-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoWorkDrive/actions/get-user-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Breadcrumb

| Action | Operation | Description |
| --- | --- | --- |
| [Get File/Folder Breadcrumbs](actions/get-file-folder-breadcrumbs.md) | read | Retrieves file or folder breadcrumbs from Zoho WorkDrive. |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Comment](actions/create-comment.md) | create | Creates a new comment in Zoho WorkDrive. |
| [Get File Comments](actions/get-file-comments.md) | read | Retrieves comments for a Zoho WorkDrive file. |

### External Share

| Action | Operation | Description |
| --- | --- | --- |
| [Create External Share Custom Link](actions/create-external-share-custom-link.md) | create | Creates an external share link in Zoho WorkDrive. |
| [Get File/Folder External Share Links](actions/get-file-folder-external-share-links.md) | read | Retrieves external share links for a Zoho WorkDrive file or folder. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Get Files in My Folders](actions/get-files-in-my-folders.md) | read | Retrieves files and folders from My Folders in Zoho WorkDrive. |

### File Or Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Get File/Folder Info](actions/get-file-folder-info.md) | read | Retrieves file or folder details from Zoho WorkDrive. |
| [Get Team Folder Files and Folders](actions/get-team-folder-files-and-folders.md) | read | Retrieves files and folders from a Zoho WorkDrive team folder. |
| [List Files/Folders inside a Folder](actions/list-files-folders-inside-a-folder.md) | read | Retrieves files and folders from a Zoho WorkDrive folder. |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create | Creates a new folder in Zoho WorkDrive. |

### Label

| Action | Operation | Description |
| --- | --- | --- |
| [Add Label to File/Folder](actions/add-label-to-file-folder.md) | create | Adds a label to a Zoho WorkDrive file or folder. |
| [Create Label](actions/create-label.md) | create | Creates a new label in Zoho WorkDrive. |
| [Get All Labels of the User](actions/get-all-labels-of-the-user.md) | read | Retrieves labels for a Zoho WorkDrive user. |

### My Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Get My Folders Id](actions/get-my-folders-id.md) | read | Retrieves private-space folder details from Zoho WorkDrive. |

### Recent File

| Action | Operation | Description |
| --- | --- | --- |
| [Get Recent Files](actions/get-recent-files.md) | read | Retrieves recent files from Zoho WorkDrive. |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search across Team](actions/search-across-team.md) | read | Finds files and folders in Zoho WorkDrive across a team. |
| [Search in My Folders](actions/search-in-my-folders.md) | read | Finds files and folders in Zoho WorkDrive within My Folders. |

### Shared File

| Action | Operation | Description |
| --- | --- | --- |
| [Get Files in Shared with Me](actions/get-files-in-shared-with-me.md) | read | Retrieves files shared with a Zoho WorkDrive user. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Teams of User](actions/get-all-teams-of-user.md) | read | Retrieves teams for a Zoho WorkDrive user. |
| [Get Team Info](actions/get-team-info.md) | read | Retrieves team details from Zoho WorkDrive. |

### Team Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Get Team Folder Info](actions/get-team-folder-info.md) | read | Retrieves team folder details from Zoho WorkDrive. |
| [Get Team Folders in a Team](actions/get-team-folders-in-a-team.md) | read | Retrieves team folders from a Zoho WorkDrive team. |

### Team Member

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Team Member](actions/get-current-team-member.md) | read | Retrieves the current team member from Zoho WorkDrive. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Info](actions/get-user-info.md) | read | Retrieves current user details from Zoho WorkDrive. |

