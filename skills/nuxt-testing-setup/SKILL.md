---
name: nuxt-testing-setup
description: 为 Nuxt 项目配置测试，单测与组件用 @nuxt/test-utils 与 Vitest，E2E 用 @nuxt/test-utils/e2e 或 Playwright runner，覆盖安装、多 project 配置与环境 mock。当用户要求为 Nuxt 配置或修复测试时使用（接入 vitest、playwright、e2e）。不适用于纯 Vue 项目、Jest、或只写用例不做配置。
---

# Nuxt 测试配置

为**已存在**的 Nuxt 项目接入单元测试与端到端测试。事实基准为 https://nuxt.com/docs/4.x/getting-started/testing，与本文冲突时以官方文档为准。

本技能只负责环境配置；用例编写规范由项目 rules 或专门的测试编写技能承担。

## 1. 改动前先探测

| 检查项 | 判断方式 | 影响 |
| --- | --- | --- |
| 包管理器 | `pnpm-lock.yaml` / `yarn.lock` / `package-lock.json` / `bun.lockb` | 安装与运行命令 |
| Nuxt 版本 | `package.json` 的 `nuxt` 字段 | Nuxt 4 默认 `srcDir` 为 `app/`，Nuxt 3 在根级；测试目录始终放项目根 |
| 模块类型 | `package.json` 的 `type` 字段 | 含 `"type": "module"` 才能用 `vitest.config.ts`，否则用 `.mts` |
| TypeScript | 是否存在 `tsconfig.json`（Nuxt 生成 `.nuxt/tsconfig.json`） | 测试目录是否需加入 TS 上下文 |
| 已有测试工具 | devDeps 中是否有 `@nuxt/test-utils`、`vitest`、`@playwright/test`、`jest` | 复用版本，避免装出两套运行器 |
| 测试目录 | 是否已有 `test/`、`tests/`、`e2e/` | 沿用现有约定，不要另起一套 |
| 是否 monorepo | `pnpm-workspace.yaml` / `workspaces` 字段，或存在 `playground/` | 被测应用根目录，决定 `rootDir` |
| 启动端口 | `package.json` 的 scripts、`.env` | E2E 的 `host` / `port` |

`@nuxt/test-utils` 若版本较旧，可能没有 `defineVitestProject`（旧版导出 `defineVitestConfig`）。先升级到最新版再按本文配置。

## 2. 三种测试环境

`@nuxt/test-utils` 把测试分成三种 project，一个文件只能命中其中一种。

| project | `environment` | 目录 | 用途 |
| --- | --- | --- | --- |
| `unit` | `node` | `test/unit/` | 纯函数、工具、不依赖 Nuxt 运行时的逻辑 |
| `nuxt` | `nuxt`（happy-dom / jsdom） | `test/nuxt/` | 组件、composable、需要 auto-imports、插件注入 |
| `e2e` | `node` | `test/e2e/` | HTTP 响应、SSR 输出、真实浏览器行为 |

规则：

- `@nuxt/test-utils/runtime` 与 `@nuxt/test-utils/e2e` 不能出现在同一个文件里，必须按目录（或后缀）拆开。
- 用 project 的 `include` glob 决定环境，不要在文件里写 `// @vitest-environment nuxt`。注释只改 DOM 环境，不会加载 `defineVitestProject` 注入的 Nuxt Vite 插件。
- 只配置用户要求的那层；纯逻辑不要放进 `nuxt` 环境，启动成本高且容易污染全局状态。

## 3. 安装

```bash
pnpm add -D @nuxt/test-utils vitest @vue/test-utils happy-dom playwright-core
```

按需追加，不要默认全装：

- `@testing-library/vue` —— 使用 `renderSuspended`
- `@playwright/test` —— 用 Playwright test runner 跑 E2E（第 8 节方案 B）
- `@vitest/coverage-v8` —— 覆盖率
- `@vitest/browser-playwright` —— Vitest Browser Mode

按探测到的包管理器替换为等价命令（`npm i -D`、`yarn add -D`、`bun add -d`）。

`playwright-core` 只在需要内置浏览器工具（`createPage`、`setup({ browser: true })`）时用；只用 `$fetch` / `fetch` 做 HTTP 级断言时可以不装。用 `@playwright/test` 作 runner 时会自带浏览器能力，两套不要混在同一个用例里。

## 4. 创建 `vitest.config.mts`

放在项目根目录。`defineVitestProject` 需要顶层 await，因此配置文件必须是 ESM：`package.json` 含 `"type": "module"` 时可用 `vitest.config.ts`，否则用 `vitest.config.mts`。

```ts
import { defineConfig } from 'vitest/config'
import { defineVitestProject } from '@nuxt/test-utils/config'

// Nuxt / 构建产物必须从 watcher 排除，否则 watch 模式会被自身构建输出唤醒，
// 造成「没改文件也一直重跑」的死循环（详见「Nuxt 专属坑」）。
const watchIgnored = [
  /[/\\]\.nuxt([/\\]|$)/,
  /[/\\]\.output([/\\]|$)/,
  /[/\\]\.nitro([/\\]|$)/,
  /[/\\]\.data([/\\]|$)/,
  /[/\\]test-results([/\\]|$)/,
  /[/\\]coverage([/\\]|$)/,
]

export default defineConfig({
  server: { watch: { ignored: watchIgnored } }, // 必须放根级，见下方说明
  test: {
    projects: [
      {
        test: {
          name: 'unit',
          include: ['test/unit/**/*.{test,spec}.ts'],
          environment: 'node',
        },
      },
      {
        test: {
          name: 'e2e',
          include: ['test/e2e/**/*.{test,spec}.ts'],
          environment: 'node',
        },
      },
      await defineVitestProject({
        test: {
          name: 'nuxt',
          include: ['test/nuxt/**/*.{test,spec}.ts'],
          environment: 'nuxt',
        },
      }),
    ],
  },
})
```

- `server.watch.ignored` **必须写在根级 `server`**，不能只写进每个 project：Vitest 的 watcher 取的是根 server（`this.vitest.vite.watcher`），per-project 的 `server.watch.ignored` 管不到它。
- 用 **RegExp** 而不是 glob：Windows 下路径是反斜杠，`**/.nuxt/**` 这类 glob 匹配不稳；RegExp 跨平台可靠。
- Vitest 5 已移除 `watchExclude`，watch 忽略一律走 Vite 的 `server.watch.ignored`。
- `defineVitestProject` 只包 `nuxt` 环境。`unit` 与 `e2e` 用普通 project，不要包进去。
- 需要改 Nuxt 环境行为时加 `test.environmentOptions.nuxt`：

  ```ts
  import { fileURLToPath } from 'node:url'
  import { defineVitestProject } from '@nuxt/test-utils/config'

  await defineVitestProject({
    test: {
      name: 'nuxt',
      include: ['test/nuxt/**/*.{test,spec}.ts'],
      environment: 'nuxt',
      environmentOptions: {
        nuxt: {
          rootDir: fileURLToPath(new URL('./playground', import.meta.url)),
          domEnvironment: 'happy-dom', // 'happy-dom'（默认）或 'jsdom'
          overrides: {},
          mock: { intersectionObserver: true, indexedDb: false },
        },
      },
    },
  })
  ```

- `intersectionObserver` 默认 `true`（空实现），`indexedDb` 默认 `false`；组件用到 IndexedDB 时显式开启。
- 测试环境变量放 `.env.test`。
- 测试文件想就近源码放置时，改用后缀区分，并同步调整 `include`：`*.unit.{test,spec}.ts`、`*.nuxt.{test,spec}.ts`、`*.e2e.{test,spec}.ts`。先选一种布局，不要目录与后缀混用。

## 5. 对齐 `nuxt.config.ts`

```ts
export default defineNuxtConfig({
  modules: ['@nuxt/test-utils/module'], // 可选，仅用于在 DevTools 里跑单测
  typescript: {
    tsConfig: {
      include: [
        // 路径相对生成的 .nuxt/tsconfig.json
        '../test/other-nuxt-context/**/*',
      ],
    },
  },
})
```

- `@nuxt/test-utils/module` 不是必需，可以跳过。
- `test/nuxt/` 与 `tests/nuxt/` 默认已在 Nuxt 的 TS 上下文内，`~/`、`@/`、`#imports` 与 auto-imports 都有类型。只有把 Nuxt 环境测试放到其他目录时才需要 `include`，且路径相对 `.nuxt/tsconfig.json`。
- `unit` 目录只在测试 import 源码别名时才需要加，不要为纯逻辑测试加 Nuxt 类型。

## 6. 目录结构与脚本

```
test/
├── e2e/
│   └── ssr.test.ts
├── nuxt/
│   ├── components.test.ts
│   └── composables.test.ts
└── unit/
    └── utils.test.ts
```

```json
{
  "scripts": {
    "test": "vitest",
    "test:run": "vitest run",
    "test:unit": "vitest run --project unit",
    "test:nuxt": "vitest run --project nuxt",
    "test:e2e": "vitest run --project e2e"
  }
}
```

CI 中不要裸跑 `vitest`（watch 模式会挂住），用 `vitest run`。

## 7. 单元与组件测试

### 7.1 冒烟测试

```ts
// test/nuxt/components.test.ts
import { expect, it } from 'vitest'
import { mountSuspended } from '@nuxt/test-utils/runtime'
import App from '~/app.vue'

it('渲染应用', async () => {
  const component = await mountSuspended(App, { route: '/' })
  expect(component.html()).toContain('<div')
})
```

`mountSuspended` 在 Nuxt 环境中挂载组件，支持 async setup 与插件注入，底层是 `@vue/test-utils` 的 `mount`；`spy: true` 后可对 `setupState` 做 mock。

用 Testing Library 断言时改用 `renderSuspended`，需要安装 `@testing-library/vue`，并在 Vitest 配置里开启 `globals: true`（Testing Library 依赖全局钩子做清理）。

### 7.2 mock Nuxt 能力

```ts
import { vi } from 'vitest'
import { mockNuxtImport, mockComponent, registerEndpoint } from '@nuxt/test-utils/runtime'

const { useStateMock } = vi.hoisted(() => ({
  useStateMock: vi.fn(() => ({ value: 'mocked storage' })),
}))

mockNuxtImport('useState', () => useStateMock)

mockComponent('MyComponent', () => import('./MockComponent.vue'))

registerEndpoint('/api/user', () => ({ name: 'test' }))
```

- `mockNuxtImport` 是宏，会被提升成 `vi.mock`，每个文件对同一个 import 只能调用一次。要在用例间切换实现，用 `vi.hoisted` 暴露 mock 函数，再在 `beforeEach` 里 `vi.resetAllMocks()` 或改实现。
- `mockComponent` 的工厂函数同样被提升，不能引用局部变量；需要 Vue API 时在工厂内 `await import('vue')`。
- `registerEndpoint` 默认匹配 `GET`，传 `{ method, handler, once }` 可改方法或只生效一次。
- 组件请求的是外部 API 时，用 Nuxt 的环境覆盖配置（`nuxt.config` 的 `$test`）把 `baseURL` 清空，让请求落到 Nitro。

### 7.3 可选：Vitest Browser Mode

需要真实浏览器 API 时（不是完整 E2E），装 `@vitest/browser-playwright`，在 `defineVitestProject` 里加 `browser: { enabled: true, provider: playwright(), instances: [{ browser: 'chromium' }] }`，并把 `setupFiles` 设为 `['@nuxt/test-utils/browser']` 以启用 `page.render` 与自动清理。

## 8. 端到端测试

两套方案，选一套为主，不要在同一目录混跑。

### 方案 A：`@nuxt/test-utils/e2e`（Vitest 内，推荐）

```ts
// test/e2e/ssr.test.ts
import { describe, expect, it } from 'vitest'
import { $fetch, setup } from '@nuxt/test-utils/e2e'

describe('首页', async () => {
  await setup({ setupTimeout: 60_000 })

  it('SSR 返回标题', async () => {
    const html = await $fetch('/')
    expect(html).toContain('<h1')
  })
})
```

`setup()` 会在 `beforeAll` / `afterAll` 等钩子里完成构建、启动服务器与清理。主要选项：

| 选项 | 默认 | 说明 |
| --- | --- | --- |
| `rootDir` | `'.'` | 被测 Nuxt 应用目录 |
| `configFile` | `'nuxt.config'` | 配置文件 |
| `setupTimeout` | 120000（Windows 240000） | 构建与启动的超时 |
| `build` / `server` | `true` | 是否构建、是否启动测试服务器；给了 `host` 时自动关闭 |
| `port` | 随机 | 测试服务器端口 |
| `host` | 无 | 直接测已运行的服务器或线上地址，跳过构建 |
| `browser` | `false` | 启动浏览器，供 `createPage` 使用 |
| `browserOptions` | — | `{ type: 'chromium' \| 'firefox' \| 'webkit', launch: {} }` |
| `runner` | `'vitest'` | `'vitest' \| 'jest' \| 'cucumber'` |
| `captureServerLogs` | `true` | 捕获服务端 stdout/stderr，改用 `getServerLogs()` 读取 |

常用 API：`$fetch(url)` 取 HTML、`fetch(url)` 取完整响应、`url(path)` 拼测试服务器地址、`getServerLogs()` / `clearServerLogs()` 断言服务端日志。

浏览器级断言：

```ts
import { createPage, setup } from '@nuxt/test-utils/e2e'

await setup({ browser: true })

const page = await createPage('/')
expect(await page.getByRole('heading', { level: 1 }).isVisible()).toBe(true)
```

`createPage('/path')` 会等 Nuxt 水合完成后再返回；后续跳转要显式 `page.goto(url('/other'), { waitUntil: 'hydration' })`，否则可能在水合前点击而偶发失败。

### 方案 B：Playwright test runner

需要 trace、多浏览器、Page Object、分片并行时用。

```bash
pnpm add -D @playwright/test
pnpm exec playwright install chromium
```

```ts
// playwright.config.ts
import { fileURLToPath } from 'node:url'
import { defineConfig, devices } from '@playwright/test'
import type { ConfigOptions } from '@nuxt/test-utils/playwright'

export default defineConfig<ConfigOptions>({
  testDir: './test/e2e',
  testMatch: '**/*.spec.ts',
  use: {
    nuxt: { rootDir: fileURLToPath(new URL('.', import.meta.url)) },
    trace: 'on-first-retry',
  },
  projects: [{ name: 'chromium', use: { ...devices['Desktop Chrome'] } }],
})
```

```ts
// test/e2e/smoke.spec.ts
import { expect, test } from '@nuxt/test-utils/playwright'

test('首页可访问', async ({ page, goto }) => {
  await goto('/', { waitUntil: 'hydration' })
  await expect(page.getByRole('heading', { level: 1 })).toBeVisible()
})
```

- `test` 必须从 `@nuxt/test-utils/playwright` 导入，它提供 `goto` fixture 并负责起停 Nuxt 服务器；`page` 仍是标准 Playwright Page。
- 也可以用 `test.use({ nuxt: { rootDir } })` 在单个文件里覆盖 Nuxt 配置。
- 禁止执行 `pnpm create playwright`（交互式），按上面的分步安装。

### 选型

| 场景 | 方案 |
| --- | --- |
| 断言 SSR HTML、API 响应、少量浏览器交互 | A（`@nuxt/test-utils/e2e`） |
| 需要 trace、视频、多浏览器、Page Object、并行分片 | B（Playwright runner） |

两套并存时把第 4 节 `e2e` project 的 `include` 收窄为 `['test/e2e/**/*.test.ts']`，Playwright 只认 `*.spec.ts`，两边 glob 不得重叠。

## 9. 隔离与 `.gitignore`

- Vitest：每个 project 的 `include` 必须精确到目录或后缀；用默认 glob 时把所有 E2E 目录加进 `exclude`。
- Playwright：`testDir` 指向 Playwright 用例目录，`testMatch` 只认 `*.spec.ts`。

```
test-results/
playwright-report/
blob-report/
playwright/.cache/
test/e2e/.auth/
coverage/
.nuxtrc
```

- **`.nuxtrc` 必须忽略。** `@nuxt/test-utils` 在 Vitest 启动 Nuxt 项目时会自动在项目根生成 `.nuxtrc`（内容形如 `setups.@nuxt/test-utils="4.4.0"`），记录当前生效的 test-utils setup 版本；每次跑测试都会重新生成，属于运行时产物，不该进版本库。`.nuxt`/`.output` 等已被 Nuxt 默认 `.gitignore` 覆盖，但 `.nuxtrc` 不会被，需显式添加。
- 验证是否生效：`git check-ignore -v <path>`，能看到命中的规则行即为正确。

## 10. 验证

```bash
pnpm exec vitest run --project unit
pnpm exec vitest run --project nuxt
pnpm exec vitest run --project e2e
pnpm exec playwright test --list   # 仅方案 B
pnpm exec playwright test          # 仅方案 B
```

- 先 `--list` 静态校验配置、目录与 glob，不启动浏览器，失败信息最干净。
- `setup()` 默认会真实构建，首次运行慢；本地调试可传 `host: 'http://localhost:3000'` 指向已启动的 dev server，跳过构建。
- 冒烟用例是否保留由用户决定；跑绿后若不需要就删掉，并在汇报中说明结果。

## 11. GitHub Actions（仅在用户要求时添加）

```yaml
name: Tests
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  vitest:
    timeout-minutes: 30
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: pnpm
      - run: pnpm install --frozen-lockfile
      - uses: actions/cache@v4
        with:
          path: ~/.cache/ms-playwright
          key: pw-${{ runner.os }}-${{ hashFiles('pnpm-lock.yaml') }}
      - run: pnpm exec playwright install --with-deps chromium
      - run: pnpm exec vitest run

  # 仅方案 B（Playwright runner）需要，没配就删掉整个 job
  playwright:
    timeout-minutes: 30
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: pnpm
      - run: pnpm install --frozen-lockfile
      - uses: actions/cache@v4
        with:
          path: ~/.cache/ms-playwright
          key: pw-${{ runner.os }}-${{ hashFiles('pnpm-lock.yaml') }}
      - run: pnpm exec playwright install --with-deps chromium
      - run: pnpm exec playwright test
      - uses: actions/upload-artifact@v4
        if: ${{ !cancelled() }}
        with:
          name: playwright-report
          path: playwright-report/
          retention-days: 30
```

- `vitest` job 里装浏览器是为了 `setup({ browser: true })` 与 `createPage`；只测 SSR HTML 时去掉安装与缓存两步。
- `pnpm/action-setup@v4` 报找不到版本时，给 `package.json` 补 `packageManager` 字段，或显式传 `with: version: 10`。
- `--with-deps` 只在 Linux 需要（装 libnss3 等系统库）。
- Nuxt 的类型检查依赖 `.nuxt/tsconfig.json`，CI 里若先跑 `vue-tsc`，需保证 `nuxt prepare` 已执行（通常由 `postinstall` 触发）。

## Nuxt 专属坑

- **Nuxt 环境会初始化整个应用。** `app.vue` 与插件都会执行，用例间不要修改全局状态；必须改时在 `afterEach` 复原。
- **`defineVitestProject` 报未导出**：`@nuxt/test-utils` 版本过旧，升级；旧版对应 API 是 `defineVitestConfig`，不要与本文写法混用。
- **`mockNuxtImport` 不能按用例重复调用。** 每个文件每个 import 一次，需要可变实现就用 `vi.hoisted` 暴露 `vi.fn()`。
- **工厂函数被提升。** `mockComponent` / `mockNuxtImport` 的工厂里引用局部变量会报未定义，改用 `await import()`。
- **`renderSuspended` 需要 `globals: true`。** 否则 Testing Library 不会自动清理，DOM 会跨文件残留。
- **`@vitest-environment` 注释不够用。** 它不会加载 Nuxt Vite 插件，环境里没有 auto-imports，换环境请改 project 的 `include`。
- **watch 模式被自己的构建产物唤醒，无限重跑。** 典型现象：用户说「我没改文件，测试却在不断重跑」，以为是卡死。根因有两层：① `test` 脚本写成裸 `vitest`，默认进 watch；② 更隐蔽的是自触发闭环——`@nuxt/test-utils/e2e` 的 `setup()` 每次构建都往**项目内**写 `.nuxt/test/<随机ID>/output/server/package.json`（源码里 `resolve(rootDir, '.nuxt', 'test', randomId)`），该路径命中 Vitest 默认 `forceRerunTriggers` 的 `**/package.json`，且 `registerWatcher()` 会 `watcher.add(forceRerunTriggers)` 主动纳入监听 → 全量重跑 → 又生成新的随机目录 → 再次命中 → 无限循环。日志里会看到递增的 `RERUN .nuxt/test/<id>/output/server/package.json x1/x2/...`。
  排查：单独跑 `vitest --watch --project e2e`（或 `test:watch`）看是否反复出现 `RERUN`。
  修复：在**根级** `server.watch.ignored` 用 RegExp 排除 `.nuxt`/`.output`/`.nitro`/`.data`/`test-results`/`coverage`（写法见第 4 节）；放进各 project 无效，因为 watcher 用的是根 Vite server。注意负向 glob（如 `['**/package.json', '!**/.nuxt/**']`）在 picomatch 数组里**不会**生效，别指望用它排除。
- **`setup()` 默认 build 很慢。** 本地调试用 `host` 指向已运行服务器；CI 保持默认，测的是构建产物。
- **水合竞态。** 只靠 `page.goto` 或 `$fetch` 后立刻点击会偶发失败，用 `waitUntil: 'hydration'` 或 `createPage`。
- **外部 API 会真的发请求。** 用 `registerEndpoint` 或 `$test` 覆盖 `baseURL`，否则 E2E 依赖网络。
- **Nuxt 4 的源码在 `app/`，测试目录仍在根。** 不要因为 `srcDir` 变化把 `test/` 挪进 `app/`，否则默认 TS 上下文与 `rootDir` 都要跟着改。
- **`playwright-core` 与 `@playwright/test` 别混。** 前者只给 `createPage` / `browser: true` 用，后者才是 runner；同时装是正常的，但要清楚各自职责。

## 完成后的汇报

简要说明：配置了哪些 project、安装了哪些依赖、`vitest.config.mts` 与 `nuxt.config.ts` 的改动、测试目录布局、新增脚本、用到的 mock、`vitest run` 与 `playwright test` 的结果（通过数量 / 失败原因）、是否新增 CI。有跳过的步骤要说明是哪一步及原因。
