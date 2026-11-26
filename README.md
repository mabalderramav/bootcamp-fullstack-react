# Task manager — Fullstack React Bootcamp

A task manager built step by step during a fullstack React bootcamp. The same idea is built twice so the two approaches can be compared:

1. **`gestor-tareas-hooks`** (repo root): a client-only app with Vite, React 19 and TypeScript. It shows hooks, a custom hook, `localStorage` persistence and concurrent rendering.
2. **`gestor-tareas-next`** (`gestor-tareas-next/`): the same domain on Next.js 16 with the App Router. It shows Server Components, streaming SSR and Server Actions.

## Features

### Vite app (client side)

- Add tasks. Empty or whitespace-only titles are ignored.
- Mark tasks as completed or pending with a checkbox.
- Filter by **Todas** (all), **Pendientes** (pending) or **Completadas** (completed).
- Search tasks by title, without matching case.
- Tasks are saved in `localStorage` under the key `mis_tareas`, so they survive a reload.
- The browser tab title shows how many tasks are pending.
- An accessible UI with screen-reader labels, `aria-live` status and `aria-busy` on the list.

### Next.js app (server side)

- `/` redirects to `/tareas`.
- The task list is rendered by an async **Server Component** and streamed with `<Suspense>`. A small artificial delay makes the loading state visible.
- New tasks are sent through a **Server Action** (`agregarTareaAction`), which validates the input and calls `revalidatePath("/tareas")`.
- Data is kept in an in-memory array on the server. It resets when the server restarts.

## React concepts covered

| Concept | Where |
| --- | --- |
| `useState`, lazy initial state | `src/hooks/useTareas.ts` |
| `useEffect` (persistence, `document.title`) | `src/hooks/useTareas.ts`, `src/App.tsx` |
| Custom hook | `src/hooks/useTareas.ts` |
| `useTransition` (filter changes) | `src/App.tsx` |
| `useDeferredValue` (search) | `src/App.tsx` |
| Server Components + `Suspense` streaming | `gestor-tareas-next/src/app/tareas/page.tsx` |
| Server Actions + `revalidatePath` | `gestor-tareas-next/src/app/actions.ts` |
| Client Component (`"use client"`) | `gestor-tareas-next/src/app/tareas/FormularioClient.tsx` |

## Tech stack

- **React 19** and **TypeScript**
- **Vite 8** for the client app
- **Next.js 16** (App Router) for the server app
- **ESLint** in both apps

## Getting started

Requirements: Node.js 20 or later and npm.

Each app has its own dependencies. Install and run them separately.

### Vite app

```bash
npm install
npm run dev        # start the dev server (http://localhost:5173)
```

| Script | Description |
| --- | --- |
| `npm run dev` | Start the Vite dev server |
| `npm run build` | Type-check (`tsc -b`) and build for production |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |

### Next.js app

```bash
cd gestor-tareas-next
npm install
npm run dev        # start the dev server (http://localhost:3000)
```

| Script | Description |
| --- | --- |
| `npm run dev` | Start the Next.js dev server |
| `npm run build` | Build for production |
| `npm run start` | Serve the production build |
| `npm run lint` | Run ESLint |

## Project structure

```
.
├── src/                          # Vite app
│   ├── main.tsx                  # Entry point
│   ├── App.tsx                   # UI: form, filters, search, list
│   ├── App.css / index.css       # Styles
│   ├── types.ts                  # Tarea and Filtro types
│   └── hooks/
│       └── useTareas.ts          # State and localStorage persistence
├── gestor-tareas-next/           # Next.js app
│   └── src/app/
│       ├── layout.tsx            # Root layout
│       ├── page.tsx              # Redirects to /tareas
│       ├── actions.ts            # Server Actions
│       ├── data/tareas.ts        # In-memory data store
│       └── tareas/
│           ├── page.tsx          # Server Component page
│           └── FormularioClient.tsx
├── AGENTS.md                     # Guide for AI coding agents
└── package.json                  # Vite app scripts and dependencies
```

## Data model

```ts
interface Tarea {
  id: number;          // created with Date.now()
  titulo: string;
  completada: boolean;
}

type Filtro = 'todas' | 'pendientes' | 'completadas';
```
