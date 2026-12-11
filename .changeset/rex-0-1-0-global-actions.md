---
"@rexnow/libs": minor
"@rexnow/rslib-plugin": minor
---

Add Rex 0.1.0 global actions, web callbacks and native alert support:

- `@rexnow/libs`: add `WidgetMetadata.globalActions`, `WidgetGlobalActionParams`, and the 0.1.0 `WidgetActionResult` fields (`openUrl`, `title`, `callbackAction`, `globalParams`), including generated Zod schemas. Add `Widget.alert` / `Widget.openWebView` typings; the local Node adaptor throws because they only exist inside the Rex App.
- `@rexnow/rslib-plugin`: generate typed declarations for `globalActions` handlers in `rex-widget-env.d.ts`.
