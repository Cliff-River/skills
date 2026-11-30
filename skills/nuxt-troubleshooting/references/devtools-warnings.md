# DevTools 警告

Nuxt DevTools 相关的废弃提示与兼容问题。当前 DevTools v4 基于 Vite DevTools，v3 的模块 API 通过兼容层继续工作，并打印带编号的 `NDT_DEP_*` 警告。

## NDT_DEP_0005 addCustomTab 已废弃

- 适用版本：Nuxt 4.5+ / DevTools 4.x / pnpm 12

### 症状

```text
[warn] [NDT_DEP_0005] `addCustomTab` is deprecated.
├▶ fix: Use `onDevtoolsReady((ctx) => ctx.docks.register(...))` instead.
╰▶ see: https://nuxt.com/modules/devtools/module-migration#ndt_dep_0005
```

### 根因

- 项目代码没有调用 `addCustomTab`，调用方是 `@nuxt/ui` 依赖的 `@nuxt/icon@2.6.3`。
- `@nuxt/icon` 依赖 `@nuxt/devtools-kit@4.2.0`，该版本把 `addCustomTab` 标记为废弃并打印此警告，但 2.6.3 发布版仍在调用。
- 上游 `nuxt/icon` 的 main 分支已迁移到 `onDevtoolsReady` + `ctx.docks.register`，npm 最新发布版尚未包含。
- 同时 Nuxt 4 默认捆绑 DevTools v3，v3 不会触发 `devtools:ready`，只打补丁会让标签静默消失。

### 修复步骤（官方 v4 路线）

1. 在 `pnpm-workspace.yaml` 增加 override，强制 DevTools v4：

```yaml
overrides:
  '@nuxt/devtools': ^4.0.0
```

2. 显式安装 DevTools。只写 override 不够，因为它是 `@nuxt/devtools-onboard` 的可选 peer，不会被自动安装：

```powershell
pnpm add -D "@nuxt/devtools@^4.0.0" --no-frozen-lockfile
```

3. 给 `@nuxt/icon` 打补丁：

```powershell
pnpm patch @nuxt/icon@2.6.3
# 编辑输出的临时目录中的 dist/module.mjs，然后
pnpm patch-commit "<上一步输出的路径>"
```

把导入改为：

```js
import { NUXT_DEVTOOLS_GROUP_ID, onDevtoolsReady } from '@nuxt/devtools-kit';
```

把 `addCustomTab({...})` 调用替换为上游写法：

```js
onDevtoolsReady((devtools) => {
  devtools.docks.register({
    id: "icones",
    title: "Ic\xF4nes",
    icon: "https://icones.js.org/favicon.svg",
    type: "iframe",
    url: "https://icones.js.org",
    groupId: NUXT_DEVTOOLS_GROUP_ID,
    category: "modules"
  });
});
```

4. 重新安装：

```powershell
pnpm install --no-frozen-lockfile
```

### 验证

- `pnpm dev` 启动日志显示 DevTools `v4.x`。
- 日志中 `NDT_DEP_` 出现次数为 0。
- 确认实际加载的是补丁模块，而不是未打补丁的残留副本。可在补丁副本中临时加一行 `console.log` 标记，启动后确认输出，再移除标记。
- 确认 `devtools:ready` 会触发且 `ctx.docks.register` 可用。可在 `nuxt.config.ts` 临时挂钩子验证后移除：

```ts
hooks: {
  'devtools:ready': (ctx) => {
    console.log(typeof (ctx as any)?.docks?.register)
  }
}
```

### 坑

- v4 会把废弃警告转发到 DevTools 的 Messages 面板，终端可能不再显示。终端没警告不等于修好了，必须确认补丁模块被加载。
- `node_modules/.pnpm` 可能残留未打补丁的旧实例。lockfile 指向补丁版本，但旧目录仍存在且可能被解析。`pnpm install --force` 不一定清干净，需要删除 `node_modules` 后重新安装再验证。
- `patches/` 目录必须提交，否则其他人或 CI 安装后补丁不生效。
- 升级 DevTools v4 会切换成 Vite DevTools 面板，首次打开需在浏览器输入终端打印的授权码，属于预期行为。

### 备选方案（保留 DevTools v3）

如果不接受 v4 的界面变化，可以保持 v3，把补丁改为直接注册 v3 钩子：

```js
nuxt.hook('devtools:customTabs', (tabs) => {
  tabs.push({ /* 原标签配置 */ });
});
```

这样能消除警告并保留标签，但仍使用 v3 API，将来升级 v4 时需要重新迁移。

### 相关

- `references/dependency-patching.md`
- 涉及文件：`pnpm-workspace.yaml`、`package.json`、`pnpm-lock.yaml`、`patches/@nuxt__icon@2.6.3.patch`
