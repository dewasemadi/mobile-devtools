# 04. Full Configuration & API Reference

Exhaustive TypeScript reference for all configuration types and options in `mobile-devtools`.

---

## 📐 `DevToolsConfig` Interface

```ts
export interface DevToolsConfig {
  enabled?: boolean;
  forceEnable?: boolean;
  defaultOpen?: boolean;
  shakeToToggle?: boolean | ShakeToToggleConfig;
  showBadge?: boolean;
  renderBadge?: (container: HTMLElement, props: BadgeRenderProps) => void;
  title?: string;
  icon?: any;
  position?: BadgePosition | BadgePositionPreset;
  initialTab?: DevToolsTabId;
  enabledTabs?: DevToolsTabId[];
  customTabs?: CustomTabDefinition[];
  theme?: DevToolsTheme;
  styles?: string;
  privacy?: PrivacyConfig;
  interceptors?: InterceptorConfig;
  autoSnapBadge?: boolean;
  container?: HTMLElement | null;
}
```

---

## ⚙️ Detailed Option Reference

| Option          | Type                                   | Default                                                   | Description                                                                                                                                                            |
| :-------------- | :------------------------------------- | :-------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `enabled`       | `boolean`                              | `true` (in dev)                                           | Enable or disable the DevTools overlay. Automatically set to `false` in production builds.                                                                             |
| `forceEnable`   | `boolean`                              | `false`                                                   | Force enable DevTools overlay in production builds for QA testing & staging previews.                                                                                  |
| `shakeToToggle` | `boolean \| ShakeToToggleConfig`       | `true`                                                    | Physical device shake motion gesture configuration options or boolean shorthand.                                                                                       |
| `title`         | `string`                               | `'DevTools'`                                              | Text title label displayed on floating badge and drawer header.                                                                                                        |
| `icon`          | `any`                                  | `undefined`                                               | Custom icon on badge header (Emoji string like `'⚡'`, SVG markup string, Image URL, or Base64 data URI).                                                              |
| `position`      | `BadgePositionPreset \| BadgePosition` | `'bottom-right'`                                          | Initial corner/edge preset (`'bottom-right'`, `'bottom-left'`, `'top-right'`, `'top-left'`, `'bottom'`, `'top'`, `'left'`, `'right'`) or coordinate object `{ x, y }`. |
| `initialTab`    | `DevToolsTabId`                        | `'console'`                                               | Default active tab when drawer opens (`'console'`, `'elements'`, `'network'`, `'storage'`, `'system'`).                                                                |
| `enabledTabs`   | `DevToolsTabId[]`                      | `['console', 'elements', 'network', 'storage', 'system']` | Array of tab IDs to enable in drawer bar.                                                                                                                              |
| `customTabs`    | `CustomTabDefinition[]`                | `[]`                                                      | Pluggable custom consumer tabs array with DOM rendering callbacks.                                                                                                     |
| `styles`        | `string`                               | `undefined`                                               | Custom raw CSS string injected into DevTools Shadow DOM root.                                                                                                          |
| `defaultOpen`   | `boolean`                              | `false`                                                   | Set to `true` to automatically open the drawer overlay when mounted.                                                                                                   |
| `showBadge`     | `boolean`                              | `true`                                                    | Show or hide the floating badge trigger button on screen.                                                                                                              |
| `renderBadge`   | `(container, props) => void`           | `undefined`                                               | Custom render callback to craft inner floating badge DOM structure while retaining drag & drop gesture handling.                                                       |
| `autoSnapBadge` | `boolean`                              | `false`                                                   | Enable magnetic snapping of badge to nearest screen edge on drag release.                                                                                              |
| `container`     | `HTMLElement \| null`                  | `null`                                                    | Target parent element for Shadow DOM host insertion (defaults to `document.body`).                                                                                     |

---

## 🏷️ `BadgeRenderProps` Interface

```ts
export interface BadgeRenderProps {
  unreadErrors: number;
  unreadWarnings: number;
  unreadTotal: number;
  isOpen: boolean;
  toggle: () => void;
  open: () => void;
  close: () => void;
}
```

---

## 📳 `ShakeToToggleConfig` Interface

```ts
export interface ShakeToToggleConfig {
  enabled?: boolean;
  threshold?: number;
}
```

| Option      | Type      | Default | Description                                                     |
| :---------- | :-------- | :------ | :-------------------------------------------------------------- |
| `enabled`   | `boolean` | `true`  | Enable or disable device shake gesture to toggle DevTools.      |
| `threshold` | `number`  | `12`    | Acceleration threshold required to trigger device shake toggle. |

---

## 🛡️ `PrivacyConfig` Interface

```ts
export interface PrivacyConfig {
  mask?: string[];
}
```

Default `mask`: `undefined` (opt-in masking. Users can supply an array of sensitive keywords to mask, e.g. `['authorization', 'cookie', 'token', 'password']`).

---

## 🎨 `DevToolsTheme` Interface

```ts
export interface DevToolsTheme {
  mode?: 'dark' | 'light' | 'auto';
  accentColor?: string;
  backgroundColor?: string;
  cardBackgroundColor?: string;
  cardBorderColor?: string;
  borderColor?: string;
  textColor?: string;
  textMutedColor?: string;
  errorColor?: string;
  warningColor?: string;
  successColor?: string;
  fontFamily?: string;
}
```

| Option                | Type                          | Default     | Description                                                  |
| :-------------------- | :---------------------------- | :---------- | :----------------------------------------------------------- |
| `mode`                | `'dark' \| 'light' \| 'auto'` | `'dark'`    | Overall DevTools theme color mode preset.                    |
| `accentColor`         | `string`                      | `undefined` | Brand accent color for buttons, active tabs, and highlights. |
| `backgroundColor`     | `string`                      | `undefined` | Background color for outer drawer and floating badge.        |
| `cardBackgroundColor` | `string`                      | `undefined` | Card and section container background color.                 |
| `cardBorderColor`     | `string`                      | `undefined` | Border color for internal card components.                   |
| `borderColor`         | `string`                      | `undefined` | Main container border color.                                 |
| `textColor`           | `string`                      | `undefined` | Primary text color.                                          |
| `textMutedColor`      | `string`                      | `undefined` | Secondary / muted label text color.                          |
| `errorColor`          | `string`                      | `undefined` | Color indicator for errors and status 5xx.                   |
| `warningColor`        | `string`                      | `undefined` | Color indicator for warnings and status 4xx.                 |
| `successColor`        | `string`                      | `undefined` | Color indicator for success status 2xx.                      |
| `fontFamily`          | `string`                      | `undefined` | Custom font family stack for all text inside Shadow DOM.     |

---

## 📡 `InterceptorConfig` Interface

```ts
export interface InterceptorConfig {
  maxLogLimit?: number;
  maxNetworkLimit?: number;
  ignoreNetworkUrls?: (string | RegExp)[];
  enableConsoleInterceptor?: boolean;
  enableFetchInterceptor?: boolean;
  enableXhrInterceptor?: boolean;
  enableWebSocketInterceptor?: boolean;
  enableSSEInterceptor?: boolean;
}
```

### Detailed `InterceptorConfig` options:

| Option                       | Type                   | Default | Description                                                        |
| :--------------------------- | :--------------------- | :------ | :----------------------------------------------------------------- |
| `maxLogLimit`                | `number`               | `200`   | Maximum number of console log items retained in buffer memory.     |
| `maxNetworkLimit`            | `number`               | `100`   | Maximum number of network requests retained in buffer memory.      |
| `ignoreNetworkUrls`          | `(string \| RegExp)[]` | `[]`    | List of URL patterns/RegExps to bypass network capture.            |
| `enableConsoleInterceptor`   | `boolean`              | `true`  | Enable or disable intercepting console log/info/warn/error.        |
| `enableFetchInterceptor`     | `boolean`              | `true`  | Enable or disable intercepting window.fetch API requests.          |
| `enableXhrInterceptor`       | `boolean`              | `true`  | Enable or disable intercepting XMLHttpRequest network requests.    |
| `enableWebSocketInterceptor` | `boolean`              | `true`  | Enable or disable intercepting native WebSocket frame traffic.     |
| `enableSSEInterceptor`       | `boolean`              | `true`  | Enable or disable intercepting EventSource (SSE) stream messaging. |
