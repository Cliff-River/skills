---
name: nuxt-troubleshooting
description: Fix Nuxt dev and build warnings such as NDT_DEP_0005 addCustomTab deprecation, module version mismatches, and pnpm patch setups. Use when Nuxt prints deprecation warnings or module errors. Do not use for general Vue coding.
---

# Nuxt 排障

按类别维护的 Nuxt 问题库。本文件只放通用流程与索引，具体问题按需读取 `references/` 下的文件。

## 通用流程

1. 判断警告是否来自项目代码。在项目源码中搜索相关 API；搜不到就说明来自依赖。
2. 在 `node_modules` 中定位调用方。注意 Grep 默认遵守 `.gitignore`，会跳过 `node_modules`；改用 `Select-String` 递归搜索，或直接指定某个包目录。
3. 查清版本关系：`pnpm list <pkg> --depth N`、`npm view <pkg> version dist-tags`。
4. 查上游是否已修复：对比 npm 发布版与 GitHub main 分支源码。
5. 修复必须验证功能未回退。不要用降低日志级别、过滤输出等方式掩盖警告。

## 问题索引

| 症状 / 错误码 | 参考文件 |
|---|---|
| `NDT_DEP_0005` `addCustomTab` 已废弃 | `references/devtools-warnings.md` |
| pnpm patch、override、peer 依赖、补丁验证 | `references/dependency-patching.md` |

新增问题后，先在本表加一行，再写参考文件。

## 记录规范

每个问题使用一个二级标题，按以下模板填写：

```markdown
## <错误码或问题名>

- 适用版本：Nuxt x / DevTools x / pnpm x

### 症状

（贴原始日志或报错）

### 根因

（调用链、版本错配、上游状态）

### 修复步骤

（可直接复制的命令与代码）

### 验证

（如何确认真的修好，而不只是警告消失）

### 坑

（容易误判的地方）

### 相关

（关联文件或其他问题）
```

要求：

- “适用版本”“验证”“坑”为必填。依赖类修复会随版本失效，缺版本信息以后无法判断是否仍适用。
- 修复步骤给可直接执行的命令，不要只写“升级依赖”这类概括。
- 验证必须能区分“真的修复”和“警告被转移或隐藏”。

## 维护规则

- `SKILL.md` 控制在 150 行以内，硬上限 500 行。
- 单个参考文件控制在 300 行以内。
- 一类问题超过 10 个，或修复流程明显独立时，拆成新的 skill。
- `references/` 只允许一层，不要嵌套引用。
- 高频错误码可补进 `description` 作为触发词，但保持在 200 字符以内；触发词过多时考虑拆分 skill。
- 定期按记录的“适用版本”回归验证，过期的条目要么更新，要么删除。

## 目录结构

```text
nuxt-troubleshooting/
├── SKILL.md
└── references/
    ├── devtools-warnings.md
    └── dependency-patching.md
```
