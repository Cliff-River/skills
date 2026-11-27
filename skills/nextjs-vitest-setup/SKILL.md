---
name: nextjs-vitest-setup
description: 为已存在的 Next.js 项目安装配置 Vitest，覆盖依赖安装、vitest 配置、tsconfig 路径别名、setup 文件、Next 模块 mock 与冒烟验证。当用户要求配置或修复 Next.js 的 Vitest 时使用（配置 vitest、接入单元测试）。不适用于 Jest、Playwright 或日常编写测试。
---

# Next.js Vitest 配置

为**已存在**的 Next.js 项目接入 Vitest。事实基准为 https://nextjs.org/docs/app/guides/testing/vitest ，与下文冲突时以官方文档为准。

本技能只负责环境配置。测试的编写规范（命名、mock 标准、覆盖率目标）由项目 rules 或专门的测试编写技能承担。

## 1. 改动前先探测

读取并记录以下信息，后续步骤据此分支。

| 检查项 | 判断方式 | 影响 |
| --- | --- | --- |
| 包管理器 | `pnpm-lock.yaml` / `yarn.lock` / `package-lock.json` / `bun.lockb` | 安装与运行命令 |
| TypeScript | 是否存在 `tsconfig.json` | 依赖、配置文件名、路径别名插件 |
| 路由形态 | `app/` / `pages/` / 两者并存 | 冒烟测试的导入路径 |
| 已有测试工具 | devDeps 中是否有 `jest`、`vitest`、`@testing-library/*` | 避免装出两套运行器，复用已有 RTL 版本 |
| 路径别名 | `tsconfig.json` 的 `compilerOptions.paths` | `vite-tsconfig-paths` |
| 模块类型 | `package.json` 的 `type` 字段 | 配置文件名用 `.mts` 还是 `.ts` |

若已存在 Jest，不要静默再装一套。先报告现状，确认切换到 Vitest 后再继续。

## 2. 安装开发依赖

TypeScript 项目：

```bash
pnpm add -D vitest @vitejs/plugin-react jsdom @testing-library/react @testing-library/dom vite-tsconfig-paths
```

JavaScript 项目（去掉 TS 专用插件）：

```bash
pnpm add -D vitest @vitejs/plugin-react jsdom @testing-library/react @testing-library/dom
```

按探测到的包管理器替换为等价命令（`npm i -D`、`yarn add -D`、`bun add -d`）。

按需追加，不要默认全装：

- `@testing-library/jest-dom` —— `toBeInTheDocument` 等 DOM 断言
- `@testing-library/user-event` —— 真实交互测试
- `@vitest/coverage-v8` —— 覆盖率

## 3. 创建 Vitest 配置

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
- 跳过第 4 步时同时删掉 `setupFiles`。

## 4. 增加 setup 文件

`tests/setup.ts`：

```ts
import '@testing-library/jest-dom/vitest'
import { afterEach } from 'vitest'
import { cleanup } from '@testing-library/react'

afterEach(() => cleanup())
```

这里的 `cleanup` 不能省。使用显式 `vitest` 导入（未开启 `globals: true`）时，React Testing Library 的自动清理不会注册，DOM 状态会跨文件残留。

`@testing-library/jest-dom/vitest` 通过导入即扩展 Vitest 的 `expect` 类型，无需额外配置 `types`。

## 5. 对齐 `tsconfig.json`

- 仅当项目开启 `globals: true` 时才加 `"types": ["vitest/globals"]`。
- 测试文件放在 `tests/` 下，不在现有 `include` 范围内时，把 `"tests/**/*"` 加入 `include`，不要为此挪动测试文件位置。

## 6. 添加脚本

```json
{
  "scripts": {
    "test": "vitest",
    "test:run": "vitest run"
  }
}
```

## 7. 用冒烟测试验证

针对真实组件写一个测试，然后用 `vitest run` 执行（不要裸跑 `vitest`，watch 模式会挂住终端与 CI）。

App Router：

```tsx
import { expect, test } from 'vitest'
import { render, screen } from '@testing-library/react'
import Page from '../app/page'

test('渲染页面标题', () => {
  render(<Page />)
  expect(screen.getByRole('heading', { level: 1 })).toBeDefined()
})
```

Pages Router 改为从 `../pages/index` 导入。冒烟测试是否保留由用户决定；跑绿后若不需要就删掉，并在汇报中说明结果。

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

## 完成后的汇报

简要说明：安装了哪些依赖、配置文件路径、setup 文件路径、新增脚本、注册的 mock、冒烟测试结果（通过 / 失败及报错）。有跳过的步骤需说明是哪一步及原因。
