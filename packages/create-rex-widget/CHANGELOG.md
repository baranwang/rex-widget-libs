# create-rex-widget

## 3.4.0

No changes in this release.

## 3.3.0

No changes in this release.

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

## 2.0.0

## 1.9.0

## 1.8.5

## 1.8.4

## 1.8.3

## 1.8.2

## 1.8.1

## 1.8.0

## 1.7.3

## 1.7.2

## 1.7.1

## 1.7.0

## 1.6.0

## 1.5.1

## 1.5.0

## 1.4.2

## 1.4.1

## 1.4.0

## 1.3.0

### Patch Changes

- f2189f8: 调整模板与依赖版本，使新项目默认兼容最新的 dev-server 与环境定义更新。

## 1.2.3

## 1.2.2

## 1.2.1

## 1.2.0

## 1.1.1

### Patch Changes

- fbc88cf: 修复 package.json 缺失 bin 字段的问题

## 1.1.0

### Minor Changes

- 38b133d: 新增脚手架相关
