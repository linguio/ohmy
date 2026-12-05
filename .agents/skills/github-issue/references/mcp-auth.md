# GitHub 官方 MCP 的本地 PAT 排查

已有可用的官方 MCP 时，直接使用。只有需要在 Codex 本机另行接入 GitHub 官方远程 MCP 时，才按本页配置 PAT。PAT 只提供给经用户授权的 GitHub 官方端点 `https://api.githubcopilot.com/mcp/`，凭据保存在本机，排查时仅输出状态。

## 先判断卡在哪一步

1. **注册**。运行 `codex mcp list`，核对当前用户配置是否列出并启用官方 MCP。GitHub 插件能创建 Issue、添加标签，仍需按实际工具清单确认它是否能设置 Type 或操作 Project。核对实际生效的 `config.toml`，默认在 macOS 的 `~/.codex/` 或 Windows 的 `%USERPROFILE%\.codex\`，设置过 `CODEX_HOME` 时以实际目录为准。
2. **凭据**。确认 Codex 进程的变量名与 `bearer_token_env_var` 完全一致，或确认 `http_headers_helper` 能从指定钥匙串读取对应条目。注册列表只能确认配置已加载。
3. **连接和工具**。完全退出并重启 Codex，开一个新聊天。核对官方 MCP 的实际工具清单。按任务检查 `issues`、`labels` 和 `projects` 对应工具。创建和更新 Issue 检查 `issue_write`，核对 Type 和标签时检查 `list_issue_types` 和 `get_label`，需要入板或更新看板字段时检查 `projects_write`。
4. **目标权限**。先用官方 MCP 读取目标仓库；涉及现有 Issue 或 Project 时，也读取对应条目。工具可见、读取成功和具有写权限是三个独立的检查。执行已授权的写入后回读；遇到权限错误时记录具体操作和错误。

## macOS

- 使用「钥匙串访问」的新建密码项目，把 PAT 放在本机「登录」钥匙串。以条目右侧「钥匙串」列为准。左侧高亮「登录」时，搜索结果仍可能包含 iCloud 条目。若右列显示 iCloud，`security find-generic-password` 搜索本地登录钥匙串时可能返回 `44`，即未命中。
- 「密码」App 的「网站」字段属于另一套界面。这里填写应用程序密码的条目名、账户和 PAT。配置中使用实际名称和账户，不沿用示例名。
- 下例仅核对条目是否能在本地登录钥匙串匹配。把名称和账户换成实际值。`0` 表示找到，`44` 表示该查询未命中。找到条目后，首次读取密码仍可能需要在 macOS 提示中许可。

```zsh
/usr/bin/security find-generic-password -s 'Codex GitHub MCP' -a 'YOUR_GITHUB_LOGIN' ~/Library/Keychains/login.keychain-db >/dev/null 2>&1
echo $?
```

- 对从 Dock 启动的 Codex，可在官方 HTTP MCP 配置中用 `http_headers_helper` 从钥匙串读取，并只将 `Authorization` 请求头交给配置的官方端点。终端里 `export` 的变量由该终端随后启动的子进程继承，已经运行的桌面 Codex 收不到。

## Windows

- 使用 GitHub 官方安装指南的 `bearer_token_env_var`，例如 `GITHUB_PAT_TOKEN`。PowerShell 的 `$env:GITHUB_PAT_TOKEN` 只对当前 PowerShell 和之后启动的子进程有效。要验证临时变量，从同一个 PowerShell 启动 Codex CLI。
- 如果已设置 Windows 用户环境变量，完全退出 Codex 后再启动。`setx` 写入的值面向之后启动的进程，当前 PowerShell 不会自动拿到新值。用下面两条检查区分当前终端和用户配置。它们只输出 `True` 或 `False`。当前终端的结果仅在从此终端启动 Codex 时可用于核对继承关系。

```powershell
Test-Path Env:GITHUB_PAT_TOKEN
[bool][Environment]::GetEnvironmentVariable('GITHUB_PAT_TOKEN', 'User')
```

- 如果 PAT 已存入 Windows 凭据管理器，需由明确配置的本机凭据读取方式交给 Codex。保存凭据本身不会创建同名环境变量。避免把 PAT 明文写入命令行、项目配置或 PowerShell profile。

参考 [GitHub 官方 Codex 安装指南](https://github.com/github/github-mcp-server/blob/main/docs/installation-guides/install-codex.md)、[Codex MCP 配置](https://learn.chatgpt.com/docs/extend/mcp)、[PowerShell 环境变量](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_environment_variables)和 [Windows setx](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/setx)。
