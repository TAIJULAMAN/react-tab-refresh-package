<div align="center">

<a id="overview"></a>

# react-tab-refresh — Automatic Memory & State Pruning for React

**Stop the memory bloat — a lightweight React library that monitors tab inactivity, DOM node count, and heap usage to automatically serialize essential state, unmount heavy component trees, and re-hydrate seamlessly when users return.**

<br />

<a id="tech-stack"></a>

<!-- Tech Stack Badges (for-the-badge style) -->

[![npm version](https://img.shields.io/npm/v/react-tab-refresh?style=for-the-badge&logo=npm&logoColor=white&color=CB3837)](https://www.npmjs.com/package/react-tab-refresh)
[![Bundle Size](https://img.shields.io/bundlephobia/minzip/react-tab-refresh?style=for-the-badge&logo=rollupdotjs&logoColor=white&color=EC4A3F)](https://bundlephobia.com/package/react-tab-refresh)
[![React](https://img.shields.io/badge/React%20%5E18.0-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript%205-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white)](https://vitest.dev/)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](#license)

<br />

<a id="cta-links"></a>

<!-- Package & CTA Links -->
<p align="center">
  <a href="https://www.npmjs.com/package/react-tab-refresh"><b>NPM Package</b></a> &nbsp;•&nbsp;
  <a href="#architecture"><b>Architecture</b></a> &nbsp;•&nbsp;
  <a href="#core-features"><b>Core Features</b></a> &nbsp;•&nbsp;
  <a href="#api-reference"><b>API Reference</b></a> &nbsp;•&nbsp;
  <a href="https://github.com/TAIJULAMAN/react-tab-refresh-package/issues"><b>Report Bug</b></a> &nbsp;•&nbsp;
  <a href="https://github.com/TAIJULAMAN/react-tab-refresh-package/issues"><b>Request Feature</b></a>
</p>

</div>

---

## Table of Contents

- [ Title & Value Proposition](#overview)
- [ Tech Stack Badges](#tech-stack)
- [ Package & CTA Links](#cta-links)
- [ The Problem & Solution](#problem-solution)
- [ Quick Start & Installation](#quick-start)
- [ Core Features & Capabilities](#core-features)
  - [ Intelligent Inactivity & Memory Pruning](#inactivity-pruning)
  - [ Persistent Prunable State Hooks](#prunable-hooks)
  - [ Lifecycle Cleanup & Rehydration](#lifecycle-cleanup)
- [ API Reference](#api-reference)
- [ Advanced Usage & Troubleshooting](#advanced-usage)
- [ Engineering Highlights & Architecture](#architecture)
  - [ System Architecture Overview](#system-architecture)
  - [ Browser Support & Capability Matrix](#browser-matrix)
- [ Project Directory Structure](#project-structure)
- [ Developer Info & Socials](#developer-info)
- [ License](#license)

---

<a id="problem-solution"></a>

## The Problem & Solution

Modern users keep web application tabs open for **days or weeks**. Over time, DOM nodes, event listeners, and JS heaps grow—leading to tab crashes, OS slowdowns, and stale background data.

When a tab becomes hidden and crosses your inactivity, memory, or DOM node thresholds, `react-tab-refresh` automatically:

1. **Serializes** essential state cleanly to `sessionStorage` via `StorageManager`.
2. **Unmounts** the heavy React subtree to release DOM nodes and heap memory.
3. **Re-hydrates** and restores your component state seamlessly the moment the user returns.

---

<a id="quick-start"></a>

## Quick Start & Installation

### Installation

```bash
npm install react-tab-refresh
# or
yarn add react-tab-refresh
# or
pnpm add react-tab-refresh
```

### 1. Wrap Your Application

```tsx
import { PruneProvider } from "react-tab-refresh";

function App() {
  return (
    <PruneProvider config={{ pruneAfter: "30m" }}>
      <MainDashboard />
    </PruneProvider>
  );
}
```

### 2. Mark Essential State

Replace `useState` with `usePrunableState` for state that should survive tree unmounting:

```tsx
import { usePrunableState } from "react-tab-refresh";

function SearchComponent() {
  const [results, setResults] = usePrunableState("search_results", []);
  const [query, setQuery] = usePrunableState("search_query", "");

  return (
    <div>
      <input
        value={query}
        onChange={(e) => setQuery(e.target.value)}
        placeholder="Search..."
      />
      {results.map((result) => (
        <div key={result.id}>{result.title}</div>
      ))}
    </div>
  );
}
```

---

<a id="core-features"></a>

## Core Features & Capabilities

<a id="inactivity-pruning"></a>

### **Intelligent Inactivity & Memory Pruning**

- **Multi-Signal Triggers**: Prune based on tab inactivity duration (`'30m'`, `'1h'`, `'2d'`, or ms), DOM node count (`maxDomNodes`), or JS heap threshold (`maxMemoryMb`).
- **Page Visibility Aware**: Tracks hidden tab transitions safely via `InactivityMonitor` without interrupting active sessions.

<a id="prunable-hooks"></a>

### **Persistent Prunable State Hooks**

- **`usePrunableState`**: Drop-in `useState` replacement with custom serialization, validation, and TTL expiration.
- **Storage Helpers**: Includes `useClearPrunableState` and `useStorageUsage` to audit or clear persisted keys on demand.

<a id="lifecycle-cleanup"></a>

### **Lifecycle Cleanup & Rehydration**

- **Graceful Teardown**: Register cleanup callbacks (`registerCleanup`) to close WebSockets or cancel timers right before pruning.
- **Smooth Return UX**: Display a custom `placeholder` skeleton during rehydration and trigger `onRehydrate` to reconnect live services.

---

<a id="api-reference"></a>

## API Reference

### `<PruneProvider>`

```tsx
<PruneProvider
  config={{
    pruneAfter: "30m",             // Time before pruning (default: '30m')
    maxMemoryMb: 600,              // Memory threshold in MB (Chrome/Edge)
    enableMemoryMonitoring: false, // Enable memory-based pruning
    maxDomNodes: 10000,            // Max DOM nodes threshold
    onPrune: () => {},             // Hook before pruning
    onRehydrate: () => {},         // Hook after rehydration
    debug: false,                  // Enable debug logs
  }}
  placeholder={<LoadingScreen />}  // Shown while rehydrating
>
  <App />
</PruneProvider>
```

| Config Option | Type | Default | Description |
| :--- | :--- | :---: | :--- |
| `pruneAfter` | `string \| number` | `'30m'` | Inactivity period before pruning (`'30m'`, `'1h'`, `'2d'`, or ms) |
| `maxMemoryMb` | `number` | `undefined` | JS heap threshold in MB (Chrome/Edge only) |
| `enableMemoryMonitoring` | `boolean` | `false` | Enables `performance.memory` monitoring |
| `maxDomNodes` | `number` | `undefined` | DOM element count threshold before pruning |
| `onPrune` | `() => void \| Promise<void>` | `undefined` | Callback executed prior to unmounting |
| `onRehydrate` | `() => void \| Promise<void>` | `undefined` | Callback executed after rehydration |
| `debug` | `boolean` | `false` | Logs pruning lifecycle events |

### `usePrunableState(key, initialValue, options?)`

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `key` | `string` | Unique storage identifier |
| `initialValue` | `T` | Fallback initial state |
| `options` | `PrunableStateOptions<T>` | Optional `serialize`, `deserialize`, `validate`, `ttl`, `onExpired`, `debug` |

```tsx
const [user, setUser] = usePrunableState(
  "current_user",
  { id: null, name: "" },
  {
    validate: (value) => value.id !== null,
    ttl: 24 * 60 * 60 * 1000,
    onExpired: () => fetchFreshUserData(),
  }
);
```

### `usePruningState()`

```tsx
const {
  isPruned,
  isRehydrating,
  metrics,
  forceRehydrate,
  registerCleanup,
  unregisterCleanup,
} = usePruningState();
```

---

<a id="advanced-usage"></a>

## Advanced Usage & Troubleshooting

### Custom Serialization (Dates, Maps, Sets)

```tsx
const [timestamp, setTimestamp] = usePrunableState("timestamp", new Date(), {
  serialize: (date) => date.toISOString(),
  deserialize: (str) => new Date(str),
});
```

### WebSocket Cleanup & Monitoring

```tsx
const { registerCleanup, metrics, isPruned, forceRehydrate } = usePruningState();

useEffect(() => {
  const ws = new WebSocket("wss://api.example.com/chat");
  registerCleanup("websocket", () => ws.close());
  return () => ws.close();
}, [registerCleanup]);
```

### Common Issues & Solutions

| Issue | Cause | Solution |
| :--- | :--- | :--- |
| **State Loss** | Non-serializable functions or class instances | Persist serializable plain data or supply `serialize`/`deserialize` |
| **Flicker on Return** | Re-mounting large trees takes frames | Pass a skeleton element to `<PruneProvider placeholder={...}>` |
| **WebSocket Drop** | Unmounting disconnects live sockets | Use `registerCleanup` before prune and `onRehydrate` to reconnect |
| **Quota Exceeded** | `sessionStorage` 5–10MB browser cap | Use `useState` for transient large arrays; persist only essential state |

### Running Tests

```bash
npm test              # Run Vitest unit suite
npm run test:coverage # Generate V8 coverage report
```

---

<a id="architecture"></a>

## Engineering Highlights & Architecture

<a id="system-architecture"></a>

### System Architecture Overview

`react-tab-refresh` pairs zero-dependency Rollup bundling (~8KB minified, ~3KB gzipped) with a decoupled monitor, storage adapter, and React context layer.

```
+-----------------------------------------------------------------------------------+
|                        React Application & PruneProvider                          |
|   PruningContext | Children Tree | Rehydration Placeholder                        |
+-----------------------------------------------------------------------------------+
                                          │
          ┌───────────────────────────────┼───────────────────────────────┐
          ▼                               ▼                               ▼
+-------------------+           +-------------------+           +-------------------+
| InactivityMonitor |           |   State Hooks     |           |  StorageManager   |
| Visibility API &  |           | usePrunableState  |           | Serializes State  |
| Memory/DOM Checks |           | usePruningState   |           | to sessionStorage |
+-------------------+           +-------------------+           +-------------------+
```

<a id="browser-matrix"></a>

### Browser Support & Capability Matrix

| Feature | Chrome | Firefox | Safari | Edge |
| :--- | :---: | :---: | :---: | :---: |
| **Page Visibility API** | ✅ | ✅ | ✅ | ✅ |
| **SessionStorage Persistence** | ✅ | ✅ | ✅ | ✅ |
| **Heap Memory Monitoring** | ✅ | ❌ | ❌ | ✅ |

_Memory monitoring (`performance.memory`) is Chrome/Edge only and gracefully falls back to inactivity and DOM node pruning on other browsers._

---

<a id="project-structure"></a>

## Project Directory Structure

```plaintext
react-tab-refresh-package/
├── examples/                           # Basic and advanced React usage examples
├── src/                                # Library TypeScript source
│   ├── __tests__/                      # Vitest + Testing Library test suite
│   ├── components/                     # PruneProvider tree lifecycle wrapper
│   │   └── PruneProvider.tsx
│   ├── context/                        # PruningContext state & cleanup registry
│   │   └── PruningContext.tsx
│   ├── core/                           # Inactivity, DOM & memory monitor
│   │   └── InactivityMonitor.ts
│   ├── hooks/                          # React hooks for state and pruning metrics
│   │   ├── usePrunableState.ts
│   │   └── usePruningState.ts
│   ├── types/                          # Public TypeScript definitions
│   │   └── index.ts
│   ├── utils/                          # Storage adapter & helpers
│   │   ├── helpers.ts
│   │   └── StorageManager.ts
│   └── index.ts                        # Public library exports
├── LICENSE                             # MIT License
├── package.json                        # Package manifest, Rollup & Vitest scripts
├── README.md                           # Comprehensive documentation
├── rollup.config.js                    # ESM/CJS & dts bundle configuration
├── tsconfig.json                       # TypeScript compiler configuration
└── vitest.config.ts                    # Vitest test configuration
```

---

<a id="developer-info"></a>

## Developer Info & Socials

`react-tab-refresh` is created and maintained by:

- **Md Shah Aman Patwary** — _Creator & Lead Software Engineer_
  - 🌐 GitHub: [@TAIJULAMAN](https://github.com/TAIJULAMAN)
  - 💼 LinkedIn: [shahamanpatwary](https://www.linkedin.com/in/shahamanpatwary/)
  - 📧 Email: [mdshahamanpatwary@gmail.com](mailto:mdshahamanpatwary@gmail.com)

---

<a id="license"></a>

## License

This project is licensed under the [MIT License](./LICENSE).

<div align="center">
  <b>Built with ❤️ to eliminate browser tab bloat in long-lived React apps</b>
</div>
