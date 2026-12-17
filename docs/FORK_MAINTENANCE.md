# 本 fork 的维护方式

本仓库是 `ffroliva/gflow-cli` 的自用 fork（`krisir/gflow-cli`），用来放**上游已修但尚未发版**的补丁，保证本机出图链路可用。

## 当前分支策略

- `develop`：= 上游 `develop` + 我们需要的热修（已合并 `krisir/image-status-fix`）。
- `krisir/image-status-fix`：单个修复的独立分支，便于将来上游发版后核对、丢弃或直接对齐。

## 已携带的自有补丁

| 补丁 | 内容 | 何时可以丢弃 |
|---|---|---|
| `fix(migrated): read a repeated image URL once in the iFxMud status reply` | iFxMud 完成帧里同一个 `/asb/` URL 每条记录出现 3 次（ids 只在头部、尺寸在第 2 次之后），旧代码按"每次出现"取导致 ids 为空、尺寸 0×0、图生成却认不出 | 上游正式发版包含同等修复后（对齐 issue #1955） |
| `fix(migrated): drive Flow's agent-settings popover build (2026-12)` | Flow 新版界面：`.settings-trigger-button` 仍隐藏在 DOM 中，Agent 设置改为提示框弹出层 `flow-agent-settings-popover > button.agent-settings-button` + `flow-settings-dialog` 弹窗；旧代码只认 `tune` 按钮，无头生图被判成 selector drift。现识别为 agent_only，并适配弹出层内的确认开关、默认设置弹窗（模型单选、长宽比下拉、数量/思考档位 toggle）、关闭按钮与 Kcr7Ub 保存回读 | 上游支持该界面后 |

## 安装到本机

```bash
cd /Users/kristar/Workspace/os_proj/gflow-cli
git checkout develop && git pull
uv tool install --force .
gflow --version
```

安装前如需回滚点，先备份：`cp -R ~/.local/share/uv/tools/gflow-cli ~/.local/share/uv/tools/gflow-cli.bak-$(date +%Y%m%dT%H%M%S)`

## 同步上游

```bash
git fetch upstream
git checkout develop
git rebase upstream/develop      # 或 git merge upstream/develop
# 若上游已包含我们的补丁，rebase 时会出现空提交，直接 skip 掉
git push origin develop
uv tool install --force .
```

## 注意

- 本 fork 只服务于本机生产，不追上游的 CI/e2e 全量，也不主动向上游提 PR（需要时另行决定）。
- Google Flow 侧有 WAF 风控：短时间内大量自动化提交会收到 `WafRejectionError (HTTP 403) PUBLIC_ERROR_UNUSUAL_ACTIVITY`，属临时限制，等待冷却后再试，不要连续重试。
