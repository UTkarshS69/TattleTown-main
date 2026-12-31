# TattleTown

![Animated chat messages appearing one after another](chat.svg)

**TattleTown** is a real-time one-to-one chat web app built with **React 18**, **Vite**, **Firebase** and **Zustand**.

## Features
- Sign up with an avatar, log in and log out (Firebase Authentication)
- Search for a user by exact username and start a chat
- Real-time text, emoji and image messages
- Chat list sorted by the latest activity
- Block user button

## Architecture

```mermaid
flowchart LR
  U[User] --> R[React app]
  R --> A[Firebase Authentication]
  R <--> F[(Cloud Firestore)]
  R --> S[(Cloud Storage)]
  R --- Z[Zustand stores]
```

## Data model

| Collection | Contents |
|---|---|
| `users` | `id`, `username`, `email`, `avatar`, `blocked` |
| `userchats` | `chats`: `chatId`, `receiverId`, `lastMessage`, `updatedAt`, `isSeen` |
| `chats` | `createdAt`, `messages`: `senderId`, `text`, `img`, `createAt` |

Uploaded images are stored under `images/` in Cloud Storage.

## How a message travels

```mermaid
sequenceDiagram
  actor A as Sender
  participant S as Storage
  participant F as Firestore
  actor B as Receiver
  opt message has an image
    A->>S: upload file
    S-->>A: download URL
  end
  A->>F: add to chats/chatId
  F-->>B: onSnapshot update
  A->>F: update both userchats entries
```

## Project structure

```text
src/
├── App.jsx            # login or chat screen
├── Components/        # login, list, chat, details, Adduser, notification
└── lib/
    ├── firebase.js    # Firebase setup
    ├── upload.js      # image upload
    ├── useUserStore.js
    └── chatStore.js
public/                # icons and images
```

## How to run

1. Create a Firebase project and enable Email/Password Authentication, Firestore and Storage.
2. Put your project settings in `src/lib/firebase.js`.
3. Create a `.env` file containing `VITE_API_KEY` with your Firebase web API key.
4. Run `npm install`, then `npm run dev`.

## Known issues
- `Login.jsx` and `Detail.jsx` import files through an absolute Windows path, so the app will not build on another computer until these are relative paths.
- The blocked state is read with a misspelled name (`isReciverBlocked`), so blocking does not show in the interface.
- Pop-up notifications do not appear, because the `Notification` component is never rendered.
