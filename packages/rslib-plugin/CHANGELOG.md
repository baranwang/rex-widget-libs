# @rexnow/rslib-plugin

## 3.4.0

### Minor Changes

- 0dc6676: Add Rex 0.1.0 global actions, web callbacks and native alert support:
  
  - `@rexnow/libs`: add `WidgetMetadata.globalActions`, `WidgetGlobalActionParams`, and the 0.1.0 `WidgetActionResult` fields (`openUrl`, `title`, `callbackAction`, `globalParams`), including generated Zod schemas. Add `Widget.alert` / `Widget.openWebView` typings; the local Node adaptor throws because they only exist inside the Rex App.
  - `@rexnow/rslib-plugin`: generate typed declarations for `globalActions` handlers in `rex-widget-env.d.ts`.

## 3.3.0

### Minor Changes

- 9a772ba: Add Rex 0.0.9 custom button and item action support:
  
  - `@rexnow/libs`: add `WidgetAction`, `WidgetEditActionParams`, `WidgetItemActionParams`, `WidgetActionResult`, `BaseWidgetModule.editActions`, and `VideoItemChild.actions` (including generated Zod schemas).
  - `@rexnow/rslib-plugin`: validate `editActions` via updated metadata schema and generate typed declarations for module `editActions` handlers in `rex-widget-env.d.ts`.

## 3.2.2

No changes in this release.

## 3.2.1

### Patch Changes

- 9c2bf2b: - `@rexnow/libs`: align `WidgetAdaptor.http.request` with Rex `WidgetShim` / `modules.rexnow.app` proxy by only reading `data` and deprecating `body`.
  - `@rexnow/rslib-plugin`: support Rslib `MultiStats` output discovery, ignore non-JS assets during post-build processing, and deduplicate generated declarations for variants sharing a `WidgetMetadata.id`.
  - `create-rex-widget`: migrate templates from deprecated `lib.autoExternal` to `output.autoExternal`.

## 3.2.0

### Minor Changes

- 13ee99c: Align environment types, WidgetAdaptor runtime, rslib-plugin type generation, and scaffold templates with the official Rex modules guide (0.0.6 / 0.0.7).

## 3.1.3

### Patch Changes

- 07946d8: Inject the host `Widget` global when evaluating widget output for type generation.

## 3.1.2

### Patch Changes

- 5d67b0c: Merge generated widget declarations when multiple modules share the same functionName.

## 3.1.1

### Patch Changes

- f08f58c: Make `VideoItemChild.link` optional so items without a detail page URL are valid.

## 3.1.0

### Minor Changes

- 0276b5c: Add optional Rex module encryption after production builds via the official encrypt API.

### Patch Changes

- ce150a8: Parse rslib `const WidgetMetadata` bundles when generating widget types.

## 3.0.1

### Patch Changes

- e70acc5: Request Rspack assets in getOutputFiles so after-build still strips exports and generates types.

## 3.0.0

### Major Changes

- ddb5a77: Rename the player from Forward to Rex and publish packages under the `@rexnow` scope.

### Minor Changes

- c325f08: Add the missing public widget env types used by official Forward demo scripts and official Rex plugins.

## 2.1.0

### Minor Changes

- ffe59a0: 多入口支持

## 2.0.0

## 1.9.0

### Minor Changes

- 1be415e: 在处理构建后的逻辑中添加空格以统一 WidgetMetadata 的格式

## 1.8.5

### Patch Changes

- aa9a68b: 修复参数 ID 包含点时生成的类型错误问题

## 1.8.4

## 1.8.3

## 1.8.2

### Patch Changes

- de78782: 修正 generateModuleFunctionType 的返回类型以确保 Promise 返回 null 值

## 1.8.1

### Patch Changes

- a0f8c18: 更新 generateModuleFunctionType 的返回类型以支持 null 值

## 1.8.0

## 1.7.3

## 1.7.2

## 1.7.1

## 1.7.0

### Minor Changes

- 960cb5f: 在 Danmu 模块中添加分段时间参数及响应接口

## 1.6.0

## 1.5.1

## 1.5.0

## 1.4.2

## 1.4.1

### Patch Changes

- c02d0fa: 完善弹幕类型定义和开发服务器功能

  - 优化弹幕相关接口类型定义，增强类型安全性
  - 改进开发服务器启动信息展示，支持显示局域网访问地址
  - 完善弹幕生成器的类型处理逻辑

## 1.4.0

## 1.3.0

### Minor Changes

- f2189f8: 新增本地开发服务器（dev-server），支持目录浏览、文件预览与本地服务启动；完善开发体验。

## 1.2.3

## 1.2.2

## 1.2.1

### Patch Changes

- 68c5be4: 替换 lodash-es 为 es-toolkit

## 1.2.0

### Minor Changes

- e521147: 增加弹幕类型插件支持

## 1.1.1

## 1.1.0

### Minor Changes

- 38b133d: 新增脚手架相关
