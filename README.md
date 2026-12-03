# VizView

A cross-platform visitor check-in app for small businesses. A tablet in the front lobby runs a guest check-in form; when a visitor checks in, the staff member they are there to see gets a push notification on their phone.

Built for a barbershop, so staff accounts are called "barbers" throughout the code.

![VizView](./assets/screenshots/0.jpg "VizView")

## Tech Stack

| Layer | Technology |
| --- | --- |
| Client | React Native 0.72, Expo SDK 49 (iOS, Android, web) |
| UI | React Native Paper, React Navigation 6 (native stack + bottom tabs) |
| Auth | Firebase Authentication (email/password, email verification, password reset) |
| Database | Cloud Firestore |
| Push notifications | Expo Notifications + Expo Push API |
| Session persistence | Firebase Auth with AsyncStorage persistence |

## Features

- **Lobby check-in:** visitors enter their name, pick a staff member from a live list, and add an optional comment.
- **Real-time push notifications:** the selected staff member's registered devices are notified as soon as the check-in is saved.
- **Role-based access:** three account types (`admin`, `barber`, `guest`), each with its own navigation tree and permissions.
- **Gated sign-up:** new accounts need an authorization code that an admin can rotate from inside the app.
- **Account management:** change username or password, and delete the account. Sensitive actions re-authenticate the user first.
- **Admin tools:** promote or demote users between `barber` and `guest`, and change the sign-up authorization code.

## Architecture

The app is a thin client that talks directly to Firebase. There is no custom backend; Firestore is the source of truth and Expo's push service delivers notifications.

```mermaid
flowchart LR
    subgraph Devices
        Kiosk["Lobby tablet<br/>(guest account)"]
        Staff["Staff phones<br/>(barber / admin)"]
    end

    subgraph Firebase
        Auth["Firebase Auth"]
        FS[("Cloud Firestore")]
    end

    Push["Expo Push API<br/>exp.host"]

    Kiosk -- "sign in" --> Auth
    Staff -- "sign in" --> Auth
    Staff -- "register push token" --> FS
    Kiosk -- "read staff list<br/>write check-in" --> FS
    Kiosk -- "POST notification" --> Push
    Push -- "deliver" --> Staff
    Staff -- "read check-ins" --> FS
```

### Check-in flow

```mermaid
sequenceDiagram
    participant V as Visitor (lobby tablet)
    participant App as VizView client
    participant FS as Firestore
    participant EP as Expo Push API
    participant B as Staff device

    Note over B,FS: On sign-in, each staff device stores its<br/>Expo push token in users/{uid}.tokens
    V->>App: Opens check-in form
    App->>FS: Query users where accountType in [barber, admin]
    FS-->>App: Staff list
    V->>App: Submits name, staff member, comment
    App->>FS: Add doc to users/{staffId}/checkins
    App->>FS: Read users/{staffId}.tokens
    loop for each device token
        App->>EP: POST /--/api/v2/push/send
        EP->>B: Push notification
    end
    B->>FS: Notifications tab reads its checkins (pull to refresh)
```

### Navigation and role-based routing

Authentication state is held in a React Context (`AuthenticatedUserProvider`). The root navigator subscribes to `onAuthStateChanged`, loads the user's `accountType` from Firestore, and picks which navigator to mount. Screens a role should not see are never registered, rather than just hidden.

```mermaid
flowchart TD
    Root{"Auth state"} -->|signed out| AuthStack
    Root -->|signed in, email not verified| Confirm["AuthStack: ConfirmEmail"]
    Root -->|signed in and verified| Tabs["TabNavigation"]

    AuthStack --> SignIn & SignUp & Forgot["ForgotPassword"]

    Tabs --> Home["HomeStack"]
    Tabs -->|barber, admin| Notif["Notifications"]
    Tabs --> Settings["Settings"]
    Tabs -->|admin only| Admin["AdminNavigation"]

    Home -->|barber, admin| HomeScreen
    Home --> Checkin["VisitorCheckin -> VisitorForm -> PostCheckin"]
    Admin --> AdminSettings & ManageBarbers
```

### Data model (Firestore)

```mermaid
erDiagram
    USERS ||--o{ CHECKINS : receives
    USERS {
        string uid PK "matches Firebase Auth uid"
        string name
        string email
        string accountType "admin | barber | guest | deleted"
        string[] tokens "Expo push tokens, one per device"
        timestamp createdAt
    }
    CHECKINS {
        string name "visitor name"
        string comment
        timestamp createdAt
    }
    VALIDATION {
        string code "sign-up authorization code (doc: authorization)"
    }
```

Check-ins are stored as a subcollection under the staff member they belong to (`users/{uid}/checkins`), so each staff member's notification feed is one scoped query with no filtering.

### Design decisions

- **Serverless.** Firebase handles auth and storage, and Expo's push service handles APNs and FCM. That kept hosting cost at zero for a single-location business.
- **Push tokens stored as an array.** `arrayUnion` adds a token for each device without duplicates, so one staff member can be signed in on several devices.
- **Soft delete.** When an account is deleted, its Firestore record is marked `accountType: 'deleted'` before the Auth user is removed, so it drops out of the staff list but the check-in history stays.
- **Routes chosen by role.** The navigators are built conditionally from `accountType`, so a guest kiosk physically cannot navigate to admin or notification screens.

## Project Structure

```
.
├── App.js                  # Theme, notification handler, push-token registration
├── firebase.js             # Firebase init (config read from env vars)
└── src/
    ├── Navigation/         # Auth context provider, root navigator, role-based stacks and tabs
    ├── screens/            # One folder per screen (SignIn, VisitorForm, Notifications, ManageBarbers, ...)
    └── components/         # Reusable UI (CustomInput, CustomButton, ConfirmActionDialog, ...)
```

## Getting Started

### Prerequisites

- Node.js 18+
- A Firebase project with Email/Password auth and Firestore enabled
- The Expo Go app, or a development build, on a physical device (push notifications do not work in simulators)

### Setup

```bash
git clone https://github.com/dpandev/vizview.git
cd vizview
npm install
```

Create a `.env` file in the project root (it is gitignored):

```
EXPO_PUBLIC_API_KEY=
EXPO_PUBLIC_AUTH_DOMAIN=
EXPO_PUBLIC_PROJECT_ID=
EXPO_PUBLIC_STORAGE_BUCKET=
EXPO_PUBLIC_MSG_SENDER_ID=
EXPO_PUBLIC_APP_ID=
```

In Firestore, create the document `validation/authorization` with a `code` field. New users must enter this code to sign up. To make the first admin, set that user's `accountType` to `admin` by hand.

```bash
npx expo start
```

## Screenshots

| Admin tools | Check-in form |
| --- | --- |
| ![Admin](./assets/screenshots/1.jpg) | ![Check-in](./assets/screenshots/2.jpg) |

## Lessons learned and next steps

Things I would change with what I know now:

- **Send notifications from the server.** The lobby tablet reads the staff member's push tokens and calls the Expo Push API itself. A Cloud Function triggered when a check-in document is created would send the notification instead, so clients never see other users' device tokens.
- **Enforce roles in Firestore security rules.** Role-based access currently comes from which navigators the client mounts. Checked-in security rules should restrict writes to `accountType` and the `validation` collection to admins, and limit each user to reading their own check-ins.
- **Validate the sign-up code on the server.** The authorization code is compared in the client. A callable Cloud Function that checks the code and creates the user record would keep the code out of client reads entirely.
- **Sequence async work correctly.** The check-in handler navigates away and fires notifications without waiting for the Firestore write. Moving to `async`/`await` throughout would make the order explicit and make errors easier to surface.
- **Build request bodies with `JSON.stringify`.** The push payload is built by string interpolation, so a quote in a visitor's name or comment produces invalid JSON.
- **Use real-time listeners.** The notification feed loads on mount and on pull-to-refresh. An `onSnapshot` listener would show new check-ins as they arrive.
- **Modernize the stack.** Move from the Firebase `compat` layer to the modular v9+ API, add TypeScript, and remove leftover development screens and placeholder social-login buttons.
- **Add tests and CI.** Unit tests for the role-based routing and the check-in flow, run on every pull request.

## License

All rights reserved. This repository is published for portfolio purposes.
