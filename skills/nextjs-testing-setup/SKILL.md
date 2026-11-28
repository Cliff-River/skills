---
name: nextjs-testing-setup
description: 为已存在的 Next.js 项目配置测试，单测用 Vitest 与 React Testing Library，E2E 用 Playwright，覆盖安装、配置、路径别名、模块 mock、webServer 与冒烟验证。当用户要求为 Next.js 配置或修复测试时使用（接入 vitest、playwright、e2e）。不适用于 Jest、非 Next 项目、或只写用例不做配置。
---

# Next.js 测试配置

为**已存在**的 Next.js 项目接入两层测试。事实基准：

- 单元测试 https://nextjs.org/docs/app/guides/testing/vitest
- 端到端测试 https://nextjs.org/docs/app/guides/testing/playwright

与本文冲突时以官方文档为准。本技能只负责环境配置；测试的编写规范（命名、mock 标准、覆盖率目标）由项目 rules 或专门的测试编写技能承担。

## 1. 先决定测试层

| 层 | 工具 | 位置 | 后缀 | 覆盖 |
| --- | --- | --- | --- | --- |
| 单元与组件 | Vitest + React Testing Library | 就近源码目录，或 `tests/` | `*.test.ts(x)` | 纯函数、hook、同步组件 |
| 端到端 | Playwright | `e2e/` | `*.spec.ts` | 真实浏览器、路由跳转、SSR 与缓存行为 |

只配置用户要求的那层，不要顺手把另一层也装上。两层都要时先做单元测试（第 3 节），再做 E2E（第 4 节），最后统一做第 5 节的隔离。

## 2. 改动前先探测

读取并记录以下信息，后续步骤据此分支。

| 检查项 | 判断方式 | 影响 |
| --- | --- | --- |
| 包管理器 | `pnpm-lock.yaml` / `yarn.lock` / `package-lock.json` / `bun.lockb` | 安装与运行命令 |
| TypeScript | 是否存在 `tsconfig.json` | 依赖、配置文件名、路径别名插件 |
| 路由形态 | `app/` / `pages/` / 两者并存 | 冒烟测试的导入路径 |
| 已有测试工具 | devDeps 中是否有 `jest`、`vitest`、`@playwright/test`、`@testing-library/*` | 避免装出两套运行器，复用已有 RTL 版本 |
| 路径别名 | `tsconfig.json` 的 `compilerOptions.paths` | `vite-tsconfig-paths` |
| 模块类型 | `package.json` 的 `type` 字段 | Vitest 配置文件名用 `.mts` 还是 `.ts` |
| 端口 | `package.json` 的 scripts、`.env`、`next.config.*` | Playwright 的 `baseURL` 与 `webServer` |
| 已有 `playwright.config.*` | 文件是否存在 | 有则复用并只补缺失项，不要重装 |

- 已存在 Jest：不要静默再装一套 Vitest。先报告现状，确认切换到 Vitest 后再继续。
- 已存在 Playwright：不要重跑安装，直接检查 `testDir`、`baseURL`、`webServer` 是否符合第 4 节。

## 3. 单元测试（Vitest）

### 3.1 安装

TypeScript 项目：

```bash
pnpm add -D vitest @vitejs/plugin-react jsdom @testing-library/react @testing-library/dom vite-tsconfig-paths
```

JavaScript 项目（去掉 TS 专用插件）：

```bash
pnpm add -D vitest @vitejs/plugin-react jsdom @testing-library/react @testing-library/dom
```

按探测到的包管理器替换为等价命令（`npm i -D`、`yarn add -D`、`bun add -d`）。按需追加，不要默认全装：

- `@testing-library/jest-dom` —— `toBeInTheDocument` 等 DOM 断言
- `@testing-library/user-event` —— 真实交互测试
- `@vitest/coverage-v8` —— 覆盖率

### 3.2 创建 Vitest 配置

放在项目根目录。项目为 TypeScript 且 `package.json` 没有 `"type": "module"` 时用 `vitest.config.mts`，否则用 `vitest.config.ts` / `vitest.config.js`。

```ts
import { defineConfig } from 'vitest/config'
import react from '@vitejs/plugin-react'
import tsconfigPaths from 'vite-tsconfig-paths'

export default defineConfig({
  plugins: [tsconfigPaths(), react()],
  test: {
    environment: 'jsdom',
    setupFiles: ['./tests/setup.ts'],
    include: ['**/*.test.{ts,tsx}'],
    exclude: ['**/node_modules/**', '**/.next/**', 'e2e/**'],
  },
})
```

- JavaScript 项目去掉 `tsconfigPaths` 及其依赖。
- 禁止手写 `resolve.alias`。`vite-tsconfig-paths` 直接读 `tsconfig.json`，保证别名只有一处来源。
- 把所有端到端目录（`e2e/`、`tests-e2e/`）加入 `exclude`，防止 Vitest 收集到 Playwright 用例。
- 跳过 3.3 时同时删掉 `setupFiles`。

### 3.3 增加 setup 文件

`tests/setup.ts`：

```ts
import '@testing-library/jest-dom/vitest'
import { afterEach } from 'vitest'
import { cleanup } from '@testing-library/react'

afterEach(() => cleanup())
```

这里的 `cleanup` 不能省。使用显式 `vitest` 导入（未开启 `globals: true`）时，React Testing Library 的自动清理不会注册，DOM 状态会跨文件残留。

`@testing-library/jest-dom/vitest` 通过导入即扩展 Vitest 的 `expect` 类型，无需额外配置 `types`。它属于 3.1 的按需清单，没装就删掉这一行，其余内容照常可用。

### 3.4 对齐 `tsconfig.json`

- 仅当项目开启 `globals: true` 时才加 `"types": ["vitest/globals"]`。
- 测试文件放在 `tests/` 下、不在现有 `include` 范围内时，把 `"tests/**/*"` 加入 `include`，不要为此挪动测试文件位置。

### 3.5 添加脚本

```json
{
  "scripts": {
    "test": "vitest",
    "test:run": "vitest run"
  }
}
```

## 4. 端到端测试（Playwright）

### 4.1 非交互安装

禁止直接执行 `pnpm create playwright`。它是交互式命令，Agent 环境没有 TTY，会挂到超时或静默选错默认值。

方式 A，手工分步（推荐，产物完全可控）：

```bash
pnpm add -D @playwright/test
pnpm exec playwright install chromium
```

方式 B，脚手架走非交互参数：

```bash
pnpm dlx create-playwright@latest --quiet --no-examples --no-browsers --browser=chromium
```

- 不要用 `pnpm create`，pnpm 自身有 `--quiet` 参数，会把该 flag 吞掉，传不到 create-playwright。
- `--browser` 默认是 `chromium,firefox,webkit`，全量约 2 GB。只测 Chrome 内核就限定 chromium。
- 未加 `--no-examples` 会生成 `tests/example.spec.ts`，与 `e2e/` 约定冲突，需要删除。

### 4.2 目录约定

```
├── e2e/
│   ├── fixtures/          # 测试夹具、登录态
│   ├── pages/             # Page Object
│   └── smoke.spec.ts
├── playwright.config.ts
└── app/ 或 src/
    └── xxx.test.tsx       # 单测就近放置
```

后缀必须区分：E2E 用 `*.spec.ts`，单测用 `*.test.ts(x)`。Vitest 与 Jest 的默认 glob 都包含 `spec`，只靠目录区分迟早会串。

### 4.3 `playwright.config.ts`

```ts
import { defineConfig, devices } from '@playwright/test'

const PORT = Number(process.env.PORT ?? 3000)
const baseURL = `http://localhost:${PORT}`

export default defineConfig({
  testDir: './e2e',
  testMatch: '**/*.spec.ts',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: process.env.CI
    ? [['github'], ['html', { open: 'never' }]]
    : [['list'], ['html', { open: 'never' }]],
  use: {
    baseURL,
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',
  },
  webServer: {
    command: process.env.CI ? 'pnpm build && pnpm start' : 'pnpm dev',
    url: baseURL,
    reuseExistingServer: !process.env.CI,
    timeout: 120_000,
    env: { PORT: String(PORT) },
  },
  projects: [{ name: 'chromium', use: { ...devices['Desktop Chrome'] } }],
})
```

要点：

- `baseURL` 必须配，否则 `page.goto('/')` 报 `Invalid URL`。
- Next 的 dev 与 start 默认都是 3000。改端口时给 `webServer.env` 传 `PORT`，不要只改 `baseURL`。
- `webServer.command` 与端口要跟第 2 节的探测结果一致，`url` 必须能真实返回 200。
- CI 一律用 `build` 后的产物启动，见「Next.js 专属坑」第一条。
- 需要多浏览器时再加 `projects`，不要默认全开：CI 时长与磁盘都会翻倍。

### 4.4 `.gitignore`

```
test-results/
playwright-report/
blob-report/
playwright/.cache/
e2e/.auth/
```

## 5. 两层隔离

- Vitest 侧：`exclude` 已包含 `e2e/**`，`include` 只认 `*.test.*`。
- Playwright 侧：`testDir: './e2e'` 配合 `testMatch: '**/*.spec.ts'`。
- 两套运行器可以共存，但不要把同一份用例交给两边跑。

`next build` 会按 `tsconfig.json` 的 `include`（默认 `**/*.ts`）对 `e2e/*.spec.ts` 做类型检查。这些文件必须能通过，否则失败会出现在构建阶段而不是测试阶段；`@playwright/test` 必须已安装，不能被移到 optional 依赖。

## 6. 冒烟验证

单元测试针对真实组件写一个，然后 `vitest run`（不要裸跑 `vitest`，watch 模式会挂住终端与 CI）：

```tsx
// tests/page.test.tsx（App Router，Pages Router 改为 ../pages/index）
import { expect, test } from 'vitest'
import { render, screen } from '@testing-library/react'
import Page from '../app/page'

test('渲染页面标题', () => {
  render(<Page />)
  expect(screen.getByRole('heading', { level: 1 })).toBeDefined()
})
```

```bash
pnpm exec vitest run
```

E2E：

```ts
// e2e/smoke.spec.ts
import { test, expect } from '@playwright/test'

test('首页可访问', async ({ page }) => {
  await page.goto('/')
  await expect(page).toHaveTitle(/.+/)
})
```

```bash
pnpm exec playwright test --list
pnpm exec playwright test
```

`--list` 能验证配置、目录、glob 是否正确，不启动浏览器，失败信息最干净。首次真跑加 `--reporter=list`，避免 HTML 报告自动打开。冒烟用例是否保留由用户决定；跑绿后若不需要就删掉，并在汇报中说明结果。

## 7. GitHub Actions（仅在用户要求时添加）

```yaml
name: Tests
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  unit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: pnpm
      - run: pnpm install --frozen-lockfile
      - run: pnpm exec vitest run

  e2e:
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

- 只配了单测时删掉 `e2e` job，只配了 E2E 时删掉 `unit` job。
- `pnpm/action-setup@v4` 若报找不到版本，是因为 `package.json` 没有 `packageManager` 字段，补上或显式传 `with: version: 10`。
- `--with-deps` 只在 Linux 需要（装 libnss3 等系统库），本地 Windows 不要加。
- `if: ${{ !cancelled() }}` 保证失败时报告仍会上传。
- 浏览器缓存的 key 必须跟 Playwright 版本挂钩，否则升级后命中旧缓存、revision 不匹配。

## Next.js 专属坑

- **Vitest 不支持 async Server Component。** 不要试图用 RTL 渲染，改为测试同步部分（抽出的子组件、数据函数），或用 E2E 覆盖。
- **`server-only` 在测试中会抛错。** 可在 setup 文件全局 mock：`vi.mock('server-only', () => ({}))`。
- **`next/font/*` 在 Next 构建外会抛错。** 按组件实际导入的模块 mock：

  ```ts
  vi.mock('next/font/google', () => ({
    Inter: () => ({ className: 'font-inter', variable: '--font-inter', style: {} }),
  }))
  ```

  组件用 `next/font/local` 时就 mock 该模块。
- **`next/navigation` 的 hook**（`useRouter`、`usePathname`、`useSearchParams`）在孤立环境中返回 `null` 或直接抛错。只 mock 当前用例需要的那个 hook，能不全量 mock 就不要全量。
- **单文件切换环境**：纯 Node 逻辑的测试在文件首行加 `// @vitest-environment node`，省掉 jsdom 初始化开销。
- **需穿过 async 路由段的导入**（如 `app/blog/[slug]/page.tsx`）通常无法测试，改为测试抽出的组件或数据函数。
- **CI 用 dev server 会产生随机失败。** 首屏按需编译可能超过 30 秒，`webServer` 或首个用例超时。CI 一律 `build` 后启动。
- **`reuseExistingServer` 在 CI 必须为 false。** 否则端口被占时会静默复用残留进程，跑的是旧代码。
- **Cache Components 会保留已访问路由。** 客户端跳转后旧页面仍隐藏在 DOM 中，locator 可能同时命中可见与隐藏路由，用可见性感知的定位器。需要断言导航瞬间的可见内容时，用 `@next/playwright` 的 `instant()`。
- **登录态不要每次用例重登。** 用 `storageState` 存到 `e2e/.auth/`（已 gitignore），在 `projects` 或 `test.use` 中复用。
- **端口冲突要显式声明。** 同时开多个项目时设 `PORT` 环境变量，并让 `baseURL` 与 `webServer.env` 同步。
- **共享浏览器缓存有权限陷阱。** 用管理员权限执行过一次 `playwright install`，普通用户后续会失败。缓存目录在 Windows 是 `%LOCALAPPDATA%\ms-playwright`；清理用 `pnpm exec playwright uninstall --all`（会波及所有项目）。

## 完成后的汇报

简要说明：配置了哪几层、安装了哪些依赖、配置文件与 setup 文件路径、`testDir` 与 `baseURL`、新增脚本、注册的 mock、`vitest run` 与 `playwright test` 的结果（通过数量 / 失败原因）、是否新增 CI。有跳过的步骤要说明是哪一步及原因。
