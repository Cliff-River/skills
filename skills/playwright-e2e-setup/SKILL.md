---
name: playwright-e2e-setup
description: 为任意前端项目安装配置 Playwright 端到端测试，覆盖非交互安装、playwright 配置、e2e 目录约定、webServer 与 baseURL、GitHub Actions 与冒烟验证。当用户要求配置 Playwright 或 E2E 测试时使用（配置 playwright、接入 e2e）。不适用于编写业务用例或组件测试。
---

# Playwright E2E 配置

为任意前端项目（Next.js、Vite、Nuxt、Astro、SvelteKit、SPA、静态站）从零接入 Playwright。事实基准为 https://playwright.dev/docs/intro ，本文与之冲突时以官方文档为准。

本技能只负责环境搭建：安装、配置、目录、首个用例、CI。用例编写规范由项目 rules 或测试编写技能承担。

## 1. 改动前先探测

| 检查项 | 判断方式 | 影响 |
| --- | --- | --- |
| 包管理器 | lock 文件 | 安装与运行命令 |
| 框架 | 依赖中的 `next` / `vite` / `nuxt` / `astro` / `@sveltejs/kit` / `@vue/cli-service` / `@angular/core` / `gatsby` / `@remix-run/dev` | `webServer.command` 与端口 |
| 启动命令与端口 | 框架默认值、`.env` 中的 `PORT`、`package.json` 的 scripts | `baseURL` 与 `webServer` 的 `command` / `url` 必须一致 |
| 是否 monorepo | 是否存在 `pnpm-workspace.yaml` / `workspaces` 字段 | 依赖装到根还是子包 |
| 已有测试 | 是否有 `playwright.config.*`、`vitest.config.*`、jest 配置 | 避免重复配置与用例互相扫描 |

框架默认启动命令与端口（`dev` 与 `preview` 端口经常不同，务必分开看）：

| 框架 | 本地启动 | CI 启动（更稳） | dev 端口 | preview 端口 |
| --- | --- | --- | --- | --- |
| Next.js | `pnpm dev` | `pnpm build && pnpm start` | 3000 | 3000 |
| Vite（Vue / React / Solid / Svelte SPA） | `pnpm dev` | `pnpm build && pnpm preview` | 5173 | **4173** |
| Nuxt | `pnpm dev` | `pnpm build && pnpm preview` | 3000 | 3000 |
| Astro | `pnpm dev` | `pnpm build && pnpm preview` | 4321 | 4321 |
| SvelteKit | `pnpm dev` | `pnpm build && pnpm preview` | 5173 | **4173** |
| Remix | `pnpm dev` | `pnpm build && pnpm start` | 3000 | 3000 |
| Vue CLI | `pnpm serve` | `pnpm build && npx serve -s dist -l 8080` | 8080 | 8080 |
| Angular | `pnpm start` | `pnpm build && npx http-server dist/<project>/browser -p 4200` | 4200 | 4200 |
| Gatsby | `pnpm develop` | `pnpm build && pnpm serve` | 8000 | **9000** |

两条规则，避免端口表本身变成错误来源：

- **dev 与 preview 端口不一致时，让 preview 显式对齐 dev**，配置里只保留一个 `PORT`。Vite 系加 `--port 5173`，Gatsby 用 `gatsby serve -p 8000`。否则第 4 节的 `baseURL` 无法同时服务本地与 CI。
- **表里没有的框架，不要猜端口。** 先手动跑一次启动命令，`curl -I http://localhost:<端口>` 确认返回 200 再写进配置。Angular、Vue CLI 等没有官方 preview 命令的，用 `serve` / `http-server` 指定端口是标准做法。

monorepo 注意：`pnpm add -D -w` 会装到工作区根。若被测应用是子包，用 `pnpm add -D --filter <pkg> @playwright/test` 装进该包，配置文件也放在该包内。

## 2. 安装（必须非交互）

禁止直接执行 `pnpm create playwright`。它是交互式命令，Agent 环境没有 TTY，会挂到超时或静默选错默认值。

下文命令以 pnpm 为例，按第 1 步探测到的包管理器等价替换：`pnpm add -D` → `npm i -D` / `yarn add -D` / `bun add -d`；`pnpm exec` → `npx` / `yarn` / `bunx`；`pnpm dlx` → `npx`。

方式 A，手工三步（推荐，产物完全可控）：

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

## 3. 目录约定

E2E 统一放项目根目录的 `e2e/`，不要用 `tests/`（会与单测抢目录名）。

```
├── e2e/
│   ├── fixtures/          # 测试夹具、登录态
│   ├── pages/             # Page Object
│   ├── smoke.spec.ts
│   └── checkout.spec.ts
├── playwright.config.ts
└── src/ 或 app/
    └── xxx.test.tsx       # 单测就近放置
```

后缀必须区分：E2E 用 `*.spec.ts`，单测用 `*.test.ts(x)`。Vitest 与 Jest 的默认 glob 都包含 `spec`，只靠目录区分迟早会串。

## 4. playwright.config.ts

```ts
import { defineConfig, devices } from '@playwright/test'

const PORT = Number(process.env.PORT ?? 3000) // 换成第 1 步探测到的端口，如 Vite 系 5173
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
  },
  projects: [{ name: 'chromium', use: { ...devices['Desktop Chrome'] } }],
})
```

要点：

- `baseURL` 必须配，否则 `page.goto('/')` 报 `Invalid URL`。
- `webServer.command` 与端口要跟第 1 步的探测结果一致，`url` 必须能真实返回 200。
- CI 一律用 `build` 后的产物启动，见第 9 节第一条。
- 需要多浏览器时再加 `projects`，不要默认全开：CI 时长与磁盘都会翻倍。

## 5. 与单测隔离

Vitest：

```ts
test: { exclude: ['**/node_modules/**', '**/.next/**', 'e2e/**'] }
```

Jest：

```js
testPathIgnorePatterns: ['/node_modules/', '<rootDir>/e2e/']
```

## 6. .gitignore

```
test-results/
playwright-report/
blob-report/
playwright/.cache/
e2e/.auth/
```

## 7. 冒烟验证

```ts
// e2e/smoke.spec.ts
import { test, expect } from '@playwright/test'

test('首页可访问', async ({ page }) => {
  await page.goto('/')
  await expect(page).toHaveTitle(/.+/)
})
```

先静态校验，再真跑：

```bash
pnpm exec playwright test --list
pnpm exec playwright test
```

`--list` 能验证配置、目录、glob 是否正确，不启动浏览器，失败信息最干净。首次真跑加 `--reporter=list`，避免 HTML 报告自动打开。

## 8. GitHub Actions

```yaml
name: Playwright Tests
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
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

- `pnpm/action-setup@v4` 若报找不到版本，是因为 `package.json` 没有 `packageManager` 字段，补上或显式传 `with: version: 10`。
- `--with-deps` 只在 Linux 需要（装 libnss3 等系统库），本地 Windows 不要加。
- `if: ${{ !cancelled() }}` 保证失败时报告仍会上传。
- 浏览器缓存的 key 必须跟 Playwright 版本挂钩，否则升级后命中旧缓存、revision 不匹配。

## 9. 常见坑

- **CI 用 dev server 会产生随机失败。** 首屏按需编译可能超过 30 秒，`webServer` 超时或首个用例超时。CI 一律 `build` 后启动。
- **`reuseExistingServer` 在 CI 必须为 false。** 否则端口被占时会静默复用残留进程，跑的是旧代码。
- **端口冲突要显式声明。** 同时开多个项目时设 `PORT` 环境变量，并让 `baseURL` 同步。
- **共享浏览器缓存有权限陷阱。** 用管理员权限执行过一次 `playwright install`，普通用户后续会失败。缓存目录在 Windows 是 `%LOCALAPPDATA%\ms-playwright`。
- **升级 Playwright 会新增 revision 目录，旧的不删。** 磁盘会持续增长，清理用 `pnpm exec playwright uninstall --all`（会波及所有项目）。
- **框架构建可能全仓类型检查。** `next build`、`tsc --noEmit`、`vue-tsc --noEmit`、Nuxt 经 `.nuxt/tsconfig.json` 继承的检查，都会把 `tsconfig.json` include 范围内的 `e2e/*.spec.ts` 纳入，这些文件必须能通过类型检查；否则构建阶段就会失败，而不是跑到测试那一步才报错。
- **登录态不要每次用例重登。** 用 `storageState` 存到 `e2e/.auth/`（已 gitignore），在 `projects` 或 `test.use` 中复用。

## 10. 完成后的汇报

说明：安装的依赖与版本、浏览器引擎、配置文件路径、`testDir`、`baseURL` 与端口、是否新增 CI 工作流、`--list` 与首次运行的结果（通过数量 / 失败原因）。跳过的步骤要说明是哪一步及原因。
