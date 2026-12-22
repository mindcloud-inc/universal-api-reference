# RAWG Video Games Database Universal API Authentication

Every RAWG Video Games Database API request through MindCloud uses a MindCloud API key. The `connectionId` chooses which RAWG Video Games Database connection runs it.

## How it works

1. [Create a MindCloud account](https://app.mindcloud.co/signup).
2. [Create a MindCloud API key](https://app.mindcloud.co/user/api-keys). Use it as the Bearer token on every request.
3. Open [Connections](https://app.mindcloud.co/credentials) and create your RAWG Video Games Database connection.
4. Close the connection modal, open the connection’s `•••` menu, and select **Copy Connection ID**.
5. Call any [RAWG Video Games Database action](README.md#actions-1) with your API key and `connectionId`.

Send the API key as `Authorization: Bearer $MINDCLOUD_API_KEY`. Send every action with `POST` and put `connectionId` in the JSON body. You can omit it when RAWG Video Games Database has a default connection or only one valid connection.
