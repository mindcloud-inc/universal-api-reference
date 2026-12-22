# <img src="https://images.mindcloud.co/apps/icons/firebase_1776870642085.png" alt="Firebase logo" width="28" height="28"> Firebase: Universal API

Manage Firebase projects and Firebase Android, iOS, and web app resources through the Firebase Management API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/firebase/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 36
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://firebase.google.com
- **Vendor API docs:** https://firebase.google.com/docs/reference/firebase-management/rest

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Firebase Projects](actions/list-firebase-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/firebase/actions/list-firebase-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (36)

### Access Token

| Action | Operation | Description |
| --- | --- | --- |
| [Get Access Token](actions/get-access-token.md) | create | Creates an access token for Firebase. |

### Android Sha Certificate

| Action | Operation | Description |
| --- | --- | --- |
| [Create Android SHA Certificate](actions/create-android-sha-certificate.md) | create | Creates an Android SHA certificate in Firebase. |
| [Delete Android SHA Certificate](actions/delete-android-sha-certificate.md) | delete | Deletes an Android SHA certificate from Firebase. |
| [List Android SHA Certificates](actions/list-android-sha-certificates.md) | read | Retrieves Android SHA certificates from Firebase. |

### Firebase Admin Sdk Config

| Action | Operation | Description |
| --- | --- | --- |
| [Get Admin SDK Config](actions/get-admin-sdk-config.md) | read | Retrieves Admin SDK config for a Firebase project. |

### Firebase Analytics Details

| Action | Operation | Description |
| --- | --- | --- |
| [Get Analytics Details](actions/get-analytics-details.md) | read | Retrieves Google Analytics details for a Firebase project. |

### Firebase Android App

| Action | Operation | Description |
| --- | --- | --- |
| [Create Android App](actions/create-android-app.md) | create | Creates an Android app in Firebase. |
| [Get Android App](actions/get-android-app.md) | read | Retrieves an Android app from Firebase. |
| [List Android Apps](actions/list-android-apps.md) | read | Retrieves Android apps from Firebase. |
| [Remove Android App](actions/remove-android-app.md) | delete | Removes an Android app from Firebase. |
| [Undelete Android App](actions/undelete-android-app.md) | update | Restores a removed Android app in Firebase. |
| [Update Android App](actions/update-android-app.md) | update | Updates an existing Android app in Firebase. |

### Firebase Android App Config

| Action | Operation | Description |
| --- | --- | --- |
| [Get Android App Config](actions/get-android-app-config.md) | read | Retrieves Android app config from Firebase. |

### Firebase App

| Action | Operation | Description |
| --- | --- | --- |
| [Search Project Apps](actions/search-project-apps.md) | read | Finds apps in a Firebase project. |

### Firebase Ios App

| Action | Operation | Description |
| --- | --- | --- |
| [Create iOS App](actions/create-ios-app.md) | create | Creates an iOS app in Firebase. |
| [Get iOS App](actions/get-ios-app.md) | read | Retrieves an iOS app from Firebase. |
| [List iOS Apps](actions/list-ios-apps.md) | read | Retrieves iOS apps from Firebase. |
| [Remove iOS App](actions/remove-ios-app.md) | delete | Removes an iOS app from Firebase. |
| [Undelete iOS App](actions/undelete-ios-app.md) | update | Restores a removed iOS app in Firebase. |
| [Update iOS App](actions/update-ios-app.md) | update | Updates an existing iOS app in Firebase. |

### Firebase Ios App Config

| Action | Operation | Description |
| --- | --- | --- |
| [Get iOS App Config](actions/get-ios-app-config.md) | read | Retrieves iOS app config from Firebase. |

### Firebase Project

| Action | Operation | Description |
| --- | --- | --- |
| [Add Firebase To Project](actions/add-firebase-to-project.md) | create | Adds Firebase to a Google Cloud project. |
| [Get Firebase Project](actions/get-firebase-project.md) | read | Retrieves a Firebase project. |
| [List Firebase Projects](actions/list-firebase-projects.md) | read | Retrieves Firebase projects. |
| [Update Firebase Project](actions/update-firebase-project.md) | update | Updates an existing Firebase project. |

### Firebase Project Analytics Link

| Action | Operation | Description |
| --- | --- | --- |
| [Add Google Analytics To Project](actions/add-google-analytics-to-project.md) | create | Adds Google Analytics to a Firebase project. |
| [Remove Analytics From Project](actions/remove-analytics-from-project.md) | delete | Removes Google Analytics from a Firebase project. |

### Firebase Web App

| Action | Operation | Description |
| --- | --- | --- |
| [Create Web App](actions/create-web-app.md) | create | Creates a web app in Firebase. |
| [Get Web App](actions/get-web-app.md) | read | Retrieves a web app from Firebase. |
| [List Web Apps](actions/list-web-apps.md) | read | Retrieves web apps from Firebase. |
| [Remove Web App](actions/remove-web-app.md) | delete | Removes a web app from Firebase. |
| [Undelete Web App](actions/undelete-web-app.md) | update | Restores a removed web app in Firebase. |
| [Update Web App](actions/update-web-app.md) | update | Updates an existing web app in Firebase. |

### Firebase Web App Config

| Action | Operation | Description |
| --- | --- | --- |
| [Get Web App Config](actions/get-web-app-config.md) | read | Retrieves web app config from Firebase. |

### Google Cloud Project

| Action | Operation | Description |
| --- | --- | --- |
| [List Available Projects](actions/list-available-projects.md) | read | Retrieves available Google Cloud projects for Firebase. |

### Operation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Operation](actions/get-operation.md) | read | Retrieves an operation from Firebase. |

