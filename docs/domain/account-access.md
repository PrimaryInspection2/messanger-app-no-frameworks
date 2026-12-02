# Account access

## Registration

```mermaid
flowchart LR
    register["Register account"] -->|Success| registered["Account registered"]
    registered -->|Automatic login| loggedIn["User logged in"]
    loggedIn --> home["Home page"]
    register -->|Failure| error["Error message shown"]
```

## Login

```mermaid
flowchart LR
    login["Log in"] -->|Success| loggedIn["User logged in"]
    loggedIn --> home["Home page"]
    login -->|Failure| error["Error message shown"]
```

## Logout

```mermaid
flowchart LR
    logout["Log out"] --> loggedOut["User logged out"]
    loggedOut --> loginPage["Login page"]
```

- **Registration.** When registration succeeds, the system creates the account, automatically logs the user in, and opens the home page. The chat list is empty.
- **Login.** When login succeeds, the system opens the home page with the user's chats.
- **Failure.** An unsuccessful registration or login shows an error message.
- **Logout.** After logging out, the user is taken to the login page.
