# 🔮 Perplexity Frontend: AI Search Chat UI

A Perplexity-style chat interface built with React 19. Users register, log in, start AI conversations that can use live web search, switch between past chats and delete them. AI answers are rendered as Markdown.

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-4-06B6D4?logo=tailwindcss&logoColor=white)
![Redux Toolkit](https://img.shields.io/badge/Redux%20Toolkit-2-764ABC?logo=redux&logoColor=white)

Backend: [perplexity](https://github.com/harry0x/perplexity) (private repo, Express + MongoDB + LangChain)

## ✨ Features

- Register and login screens, session restored through the JWT cookie (`get-me`).
- Protected dashboard: unauthenticated users are redirected to `/login`.
- Chat dashboard with a sidebar of previous chats, new chat, switch chat and delete chat.
- Messages loaded per chat from the API and AI replies rendered with `react-markdown` and GitHub-flavoured Markdown (`remark-gfm`).
- Global state for auth and chats with Redux Toolkit slices, API logic in custom hooks.
- Axios with `withCredentials` so the auth cookie is sent on every request.
- Socket.IO client connection to the backend (currently only connects and logs).

## 🧭 Routes

| Path | Page | Auth |
| --- | --- | --- |
| `/` | Dashboard (chat) | Required |
| `/dashboard` | Redirects to `/` | n/a |
| `/login` | Login | No |
| `/register` | Register | No |

## 🛠 Tech Stack

| Part | Used |
| --- | --- |
| UI | React 19 |
| Build tool | Vite 7 |
| Styling | Tailwind CSS 4 (`@tailwindcss/vite`) |
| State | Redux Toolkit, React-Redux |
| Routing | React Router 7 |
| HTTP | Axios |
| Realtime | socket.io-client |
| Markdown | react-markdown, remark-gfm |
| Linting | ESLint 9 |

## 📁 Project Structure

```
perplexity-front/
├── index.html
├── vite.config.js
└── src/
    ├── main.jsx
    ├── app/                 # App.jsx, app.routes.jsx, app.store.js, index.css
    └── features/
        ├── auth/            # auth.slice.js, Login/Register pages, Protected, useAuth, auth.api.js
        └── chat/            # chat.slice.js, Dashboard page, useChat, chat.api.js, chat.socket.js
```

## 🚀 Run Locally

This app needs the backend running on `http://localhost:3000` (the API URL is hardcoded in `src/features/*/service/*.js`).

```bash
git clone https://github.com/harry0x/perplexity-front.git
cd perplexity-front
npm install
npm run dev        # http://localhost:5173
```

| Script | What it does |
| --- | --- |
| `npm run dev` | Start the Vite dev server |
| `npm run build` | Production build |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |

No environment variables are used by the frontend.

## 👤 Developer

**Hari Krishan** ([@harry0x](https://github.com/harry0x)), Full-Stack Developer
