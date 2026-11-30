# 依赖补丁与版本对齐

处理上游依赖未发布修复、版本错配、peer 依赖问题时的通用做法。

## 选择手段

| 情况 | 做法 |
|---|---|
| 新版本已修复，只是项目版本旧 | 升级依赖 |
| 新版本已修复，但被其他依赖的版本范围卡住 | `overrides` 强制版本 |
| 上游 main 已修复但 npm 未发布 | `pnpm patch` 落地同样的改动 |
| 警告只是被转移、功能未受影响 | 不算修复，继续定位调用方 |

## pnpm patch 流程

```powershell
pnpm patch <pkg>@<version>
# 编辑输出目录中的文件
pnpm patch-commit "<输出目录>"
pnpm install --no-frozen-lockfile
```

- pnpm 12 把 `patchedDependencies` 写在 `pnpm-workspace.yaml`，不是 `package.json`。
- `patches/` 目录必须提交，否则其他人或 CI 不会应用补丁。
- 补丁内容优先照搬上游已合并的改动，不要自创兼容层。

## override 与可选 peer

- `@nuxt/devtools` 是 `@nuxt/devtools-onboard` 的可选 peer，只加 `overrides` 不会安装它，需要同时显式加为 devDependency。
- 修改 override 后，frozen lockfile 会报 `ERR_PNPM_LOCKFILE_CONFIG_MISMATCH`，使用 `--no-frozen-lockfile`。
- 想了解实际版本关系，用 `pnpm list <pkg> --depth N`，不要只看 `node_modules` 目录。

## 验证补丁真的生效

1. 在补丁副本里临时加一行 `console.log` 标记。
2. 启动项目，确认标记输出。
3. REMOVE 标记，避免污染依赖。

`node_modules` 中可能存在多个同版本实例（不同 peer 组合），补丁只应用到被解析的那个。若标记没有输出，说明加载的是未打补丁副本。

## 常见坑

- `pnpm install --force` 不一定清掉残留的旧实例；必要时删除 `node_modules` 后重装再验证。
- 终端里警告消失不代表修复。DevTools v4 会把废弃警告转发到 Messages 面板，需要确认调用方不再使用废弃 API。
- 不要用降低日志级别、过滤输出等方式掩盖警告。
- 直接修改 `node_modules` 只能用于临时验证，最终必须通过 `pnpm patch` 固化。

## pnpm store

- 仓库根目录的 `.pnpm-store` 是内容寻址缓存，可删除，下次安装会重新生成。
- 加入 `.gitignore`，不要提交。
- 想放到用户目录，可设置 `pnpm config set store-dir`。
