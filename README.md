<div align="center">

# 🏠 Haven Chat

**A chat app for people renting homes in Pune. Ask it about flats, viewings, repairs or your rent agreement.**

[![Live demo](https://img.shields.io/badge/Live_demo-open_the_app-0f766e?style=for-the-badge)](https://yan-12ai.github.io/haven-chat/)
[![CI](https://github.com/yan-12ai/haven-chat/actions/workflows/ci.yml/badge.svg)](https://github.com/yan-12ai/haven-chat/actions/workflows/ci.yml)

![React](https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)

<img src="docs/screenshot.png" alt="Haven Chat showing flat listings and an answer about security deposits" width="850">

</div>

Haven is a made-up assistant, and this is the frontend for it. Replies stream in word by word, like a real chatbot. There's a mock API so it works without a backend, and you can point it at a real server with one environment variable.


Tip: type `simulate error` in a message to see what happens when a reply fails. The first try breaks halfway and Try again fixes it.

## Features

- Replies stream in with a typing indicator, and a Stop button cancels them (`AbortController`)
- Every state has its own UI: empty chat with suggested prompts, waiting, streaming, done, stopped, and error with retry
- Replies support markdown (lists, bold, quotes, tables). HTML in a reply is shown as text, never run
- Multiple conversations in a sidebar grouped by date (Today, Yesterday...), saved in `localStorage`, with delete
- Works on mobile: the sidebar becomes a slide-in drawer, with padding for phones with a notch
- Accessibility: labelled buttons, visible focus, Escape closes the drawer, screen readers hear when a reply finishes or fails, and animations turn off if you prefer reduced motion
- Small details:
  - the text box grows as you type
  - Enter sends and Shift+Enter adds a new line (Enter is ignored while typing with a Japanese/Chinese keyboard)
  - a character counter shows up near the limit
  - the chat only auto-scrolls if you're already at the bottom, otherwise there's a "jump to latest" button
  - replies can be copied
- Tests with Vitest and React Testing Library, and GitHub Actions runs lint, type check, tests and build

## How to run it

```bash
npm install
npm run dev        # http://localhost:5173
```

Other scripts:

```bash
npm run build       # type check + production build into dist/
npm run preview     # serve the production build
npm test            # run the tests once
npm run test:watch  # re-run tests when files change
npm run lint        # oxlint
npm run typecheck   # TypeScript only
```

### Environment variables

Copy `.env.example` to `.env.local`:

- `VITE_API_BASE_URL`: URL of the chat backend. Leave it empty to use the mock API
- `VITE_MOCK_TOKEN_DELAY_MS`: delay between words in the mock (default 35 ms)

Only variables starting with `VITE_` reach the browser, so don't put secrets in them. They're all read in `src/config.ts`.

## Project structure

```
src/
  App.tsx                  layout: sidebar / drawer + chat
  config.ts                reads the env variables
  types.ts                 Message, Conversation, MessageStatus
  state/
    chatReducer.ts         reducer with every state change
    ChatContext.tsx        provider: reducer + streaming + saving
  services/
    chatApi.ts             streamReply(), the only thing the UI calls
    mockApi.ts             fake backend with canned replies
    httpApi.ts             real backend over Server-Sent Events
  hooks/
    useStickToBottom.ts    auto-scroll
  components/              Sidebar, ChatHeader, EmptyState, MessageList,
                           MessageBubble, Markdown, ChatInput, TypingIndicator
  index.css                Tailwind + design tokens (@theme)
```

## How it works

State is handled with `useReducer` and Context instead of a library like Redux. All the changes (add a message, add a word, set a status, retry) are in one reducer function, which is easy to test in `chatReducer.test.ts`. For an app this size Context is enough.

State and actions are in two separate contexts. Words arrive about every 35 ms, and components that only need actions (like the New chat button) use the actions context, which never changes, so they don't re-render while a reply streams.

Each message has one `status` instead of several true/false flags: `pending -> streaming -> done | stopped | error`. That way it can't be "loading" and "error" at the same time, and each status shows exactly one thing in the UI.

The UI doesn't know where replies come from. Components call `streamReply(history, { onToken, signal })`, and `config.ts` decides whether that goes to the mock or a real server. So I could build the whole UI before having a backend.

For streaming I used `fetch` with a `ReadableStream` instead of `EventSource`, because `EventSource` only does GET requests and can't send the conversation as JSON. Reading the stream myself also lets Stop cancel it with `AbortController`. Half-received events are kept in a buffer until the rest arrives.

`MessageBubble` and `Markdown` use `React.memo`, so only the message being streamed re-renders on each word. `localStorage` is only written when nothing is streaming, not on every word.

`useStickToBottom` only follows new messages if you're near the bottom. If you scroll up to read, it leaves you there. It uses `useLayoutEffect` so the scroll happens before the screen paints and nothing flickers.

For security, markdown is rendered without `rehype-raw`, so HTML in a reply is shown as text (there's a test for this). Links open with `rel="noopener noreferrer"` and I never use `dangerouslySetInnerHTML`.

All colours and border radii are defined once in `@theme` in `index.css`, and Tailwind v4 turns them into classes like `bg-surface` and `text-muted`.

Some edge cases I handled:
- reloading the page during a reply marks it as stopped instead of leaving a blinking cursor forever
- retry rebuilds the history without the failed reply
- New chat won't create a second empty chat
- switching chats cancels the current reply
- if `localStorage` fails (private mode, storage full) the app still works

## Using a real backend

Set `VITE_API_BASE_URL`. The app sends `POST {base}/chat` with `{ messages: [{ role, content }] }` and expects a `text/event-stream` response like:

```
data: {"token":"Hello"}
data: {"token":" there"}
data: [DONE]
```

Errors can be sent as `data: {"error":"message"}` or as a normal JSON error response.

## Things I want to add

- Dark mode
- Rename and search conversations
- Edit and resend a message
- Virtual scrolling for very long chats
- An end-to-end test with Playwright
