# AGY Commander

这是一个反向编排原型：由 Antigravity CLI（`agy`）担任指挥官，按任务需要调用本机的 Claude Code 或 Codex。

## 安装

在插件目录执行：

```bash
agy plugin validate /absolute/path/to/agy-commander --json
agy plugin install /absolute/path/to/agy-commander
```

安装后重启 AGY CLI/Antigravity 会话，让新技能进入技能注册表。

## 使用

```text
请先让 Codex 只读分析当前仓库的认证链路，返回文件和风险，不要修改文件。
```

```text
请让 Claude Code 在当前仓库实现这个修复，只改 packages/core 下相关文件，运行对应测试；不要提交或推送。
```

```text
先让 Codex 写实现方案，再让 Claude Code 独立审查方案，最后由你汇总，不要让任何 worker 修改文件。
```

## 设计边界

- AGY 负责拆解、选择 worker、整合和验收。
- Claude Code 与 Codex 通过本机 CLI 被调用，不共享对方的会话状态。
- 同一工作区不并发运行两个写入型 worker。
- 默认使用各 CLI 的权限控制，不使用绕过审批或沙箱的参数。
- 提交、推送、删除、修改全局配置等操作仍需用户明确授权。
