# Skills

个人维护的 AI Agent 技能（Skill）集合，用于把常见工程配置工作固化成可复用的操作手册。每个技能是一个独立目录，核心文件为 `SKILL.md`。

## 技能列表

| 技能 | 用途 | 不适用 |
| --- | --- | --- |
| [nextjs-testing-setup](skills/nextjs-testing-setup/SKILL.md) | 为已存在的 Next.js 项目配置测试：Vitest + React Testing Library 单测、Playwright E2E、路径别名、Next 模块 mock、`webServer`、CI | Jest、非 Next 项目、只编写用例 |
| [nuxt-testing-setup](skills/nuxt-testing-setup/SKILL.md) | 为已存在的 Nuxt 项目配置测试：`@nuxt/test-utils` 多 project（unit / nuxt / e2e）、Nuxt 环境挂载与 mock、两种 E2E 方案、CI | 纯 Vue 项目、Jest、只编写用例 |

两个技能各自覆盖单元测试与端到端测试两层，互不依赖。跨框架的 Playwright 通用知识（非交互安装、目录与后缀隔离、`baseURL` 与 CI 浏览器缓存）已分别并入对应框架技能，不再单独维护。

## 目录结构

```
skills/
├── nextjs-testing-setup/
│   └── SKILL.md
└── nuxt-testing-setup/
    └── SKILL.md
```

## 使用方式

把需要的技能目录整体复制到所用客户端的 skills 目录即可，例如全局个人技能目录，或项目内的技能目录：

```bash
cp -r skills/nextjs-testing-setup <你的客户端 skills 目录>/
```

客户端通过 `SKILL.md` 文件头部的 `name` 与 `description` 判断何时加载该技能，因此描述需写清「什么时候用」和「什么时候不用」。

## 技能文件格式

```markdown
---
name: skill-name
description: 一句话说明能力边界与触发条件（含不适用的场景）
---

# 标题

正文：探测、步骤、配置代码、常见坑、完成后的汇报。
```

本仓库的写作约定：

- **描述即路由**。`description` 同时承担触发与排除，避免与其他技能抢活。
- **先探测再改动**。开头用表格列出需要读取的项目信息（包管理器、框架、端口、已有配置），后续步骤据此分支。
- **先分层再动手**。开头先判断要配单元测试、端到端测试还是两者都配，两层通过目录（`e2e/`）与后缀（`*.spec.ts` / `*.test.tsx`）隔离。
- **命令必须非交互**。Agent 环境没有 TTY，交互式脚手架会挂死，一律使用显式参数或分步安装。
- **给可验证的收尾**。每篇都提供静态校验与真实运行两步验证，并在结尾说明需要汇报的内容。
- **事实基准外链**。涉及第三方工具的，标明官方文档地址，冲突时以官方文档为准。
- **只做边界内的事**。配置类技能不承担测试编写规范，那属于项目 rules 或专门的测试技能。

## 新增技能

1. 在 `skills/` 下新建以技能名命名的目录。
2. 编写 `SKILL.md`，填写 `name`、`description` 与正文步骤。
3. 在本 README 的技能列表表格中补一行。
