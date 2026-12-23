# FriendAIX

FriendAIX 是一个安全配置 Claude Code、Codex CLI 和 OpenCode 的交互式命令行工具，同时提供可复用的事务配置核心库。

```bash
npx friendaix@latest
```

[CLI 安装包](https://www.npmjs.com/package/friendaix) · [核心库](https://www.npmjs.com/package/friendaix-core) · [最新发布](https://github.com/YouRen1320/friendaix/releases/latest) · [变更记录](./CHANGELOG.md)

## 预览后，编辑器又改了配置怎么办？

如果预览和确认之间发生了修改，[事务执行器](./packages/configurator-core/src/transaction.ts)会比对文件快照，发现计划过期就停止写入。一次更新涉及多个文件时，每个文件单独原子替换。中途失败时，只回滚这次已经写过的文件。进程中断后的恢复流程见[架构说明](./docs/architecture.md)。

在仓库根目录运行 `npm ci`，再运行 `npm test --workspace=friendaix-core -- transaction.test.ts`。[事务测试](./packages/configurator-core/test/transaction.test.ts)在临时目录模拟过期计划和写入中断，检查用户后来保存的内容能否保留。

## 为什么有两个包

| 包                                               | 用途                                             |
| ------------------------------------------------ | ------------------------------------------------ |
| [`friendaix`](./packages/friendaix-cli)          | FriendAIX 品牌、站点、模型选择和交互式 CLI       |
| [`friendaix-core`](./packages/configurator-core) | 可复用的客户端 adapter、原子写入、事务备份和恢复 |

品牌、服务地址和默认模型只存在于 CLI preset；文件事务和客户端配置能力可以被其他项目直接复用。

## CLI 用法

CLI 运行需要 Node.js 20.12 或更高版本。

```bash
friendaix                       # 交互主菜单
friendaix configure             # 配置客户端
friendaix configure --dry-run   # 只查看文件变更，不写入或执行启动恢复
friendaix configure --skip-probe # 跳过 API 自检
friendaix restore               # 恢复事务备份
friendaix sites                 # 选择默认线路
friendaix doctor                # 只读环境诊断
friendaix --help
friendaix --version
```

配置步骤：

1. 检查线路并使用已保存的健康默认线路。
2. 选择客户端。
3. 通过不回显的密码输入框输入 API Key。
4. 从服务端读取可用模型，避免写入不存在的硬编码模型。
5. 展示完整文件计划；替换 Codex ChatGPT 登录等破坏性变更需要再次确认。
6. 创建整次操作事务备份并原子写入所有文件。
7. 可选地发送极小 API 请求做连接自检。

## 会修改哪些文件

| 客户端      | 文件                                                                                        |
| ----------- | ------------------------------------------------------------------------------------------- |
| Claude Code | `~/.claude/settings.json`                                                                   |
| Codex CLI   | `~/.codex/auth.json`、`~/.codex/config.toml`                                                |
| OpenCode    | `~/.local/share/opencode/auth.json`、`~/.config/opencode/opencode.json` 或 `opencode.jsonc` |

表中是默认位置。CLI 同时遵循 `CLAUDE_CONFIG_DIR`、`CODEX_HOME`、`OPENCODE_CONFIG_DIR`、`XDG_CONFIG_HOME`、`XDG_DATA_HOME` 和 Windows `LOCALAPPDATA`；自定义目录必须是绝对路径。

FriendAIX 自己只保存非敏感状态到 `~/.friendaix/state.json`。API Key 不会保存在 FriendAIX state 中。

事务备份位于 `~/.friendaix/backups/<operation-id>/`：

- `manifest.json` 记录目标文件原来是否存在、权限和 SHA-256。
- 已存在文件的原内容存放在私有 `files/` 目录。
- 原来不存在的文件在恢复时会被删除，而不是遗留在用户目录中。
- 恢复前会再备份一次当前状态，恢复失败会尝试自动回滚。
- adapter 读取文件时会记录 SHA-256；应用计划前若文件已被其他程序修改，FriendAIX 会拒绝覆盖并要求重新生成计划。

在 POSIX 系统上，含密钥的配置文件、state 和备份使用 `0600`，FriendAIX 状态及备份目录使用 `0700`。Windows 上 Node.js 的 `chmod` 不能表达完整 NTFS ACL，文件会继承当前用户目录的访问控制。

为避免原子替换破坏 dotfiles 管理关系，FriendAIX 只修改普通文件；如果受管配置路径是符号链接或其他特殊文件，FriendAIX 会拒绝写入并保留原状。请直接配置链接指向的真实文件，或在运行前改回普通文件。

## 安全和数据流

- FriendAIX 不包含遥测。
- API Key 只发送给所选 FriendAIX API 站点，并写入所选客户端的官方配置位置。
- `/models` 请求用于读取模型清单。
- 配置自检会发送一个极小请求，可能产生极少量 API 费用；可用 `--skip-probe` 跳过。
- `doctor` 和 `configure --dry-run` 不执行 state 迁移或中断事务恢复；普通配置、恢复、线路和交互菜单启动时才执行维护。
- Codex 如果当前使用 ChatGPT 登录，切换到 FriendAIX API Key 会移除本地 OAuth token。CLI 会在执行前明确提示，事务备份可恢复原 `auth.json`。
- OpenCode 密钥写入其独立 credential store，普通 `opencode.json` 只保存 provider、地址和模型。
- OpenCode 同时存在 JSON 与 JSONC 时会更新高优先级的 JSONC，并从旧 JSON 中移除 FriendAIX 明文密钥；其他 JSONC 注释保持不变。
- 不要提交 `~/.claude`、`~/.codex`、`~/.config/opencode`、`~/.local/share/opencode` 或 `~/.friendaix` 中的任何文件。

安全问题请参阅 [SECURITY.md](./SECURITY.md)，从 0.2 升级请参阅 [MIGRATION.md](./MIGRATION.md)。

## 开发

开发和完整测试需要 Node.js 20.19 或更高版本（当前 Vite/Vitest/ESLint 工具链要求）；CI 另用已构建 tarball 验证 Node.js 20.12 运行兼容性。

```bash
npm ci
npm run check
npm test
npm run build
npm run pack:check
npm run smoke
```

测试全部使用临时 HOME，不会读取或修改开发者的真实 AI 客户端配置。

架构和扩展方式见 [docs/architecture.md](./docs/architecture.md)，贡献流程见 [CONTRIBUTING.md](./CONTRIBUTING.md)。

## 发布

两个 npm 包已经完成 Trusted Publishing/OIDC 配置，不在仓库或本地 `.npmrc` 保存长期写入 token。发布工作流只接受属于 `main` 的正式 GitHub Release，并在发布前校验三处版本、包内容、公共类型、生产依赖审计和完整测试。

维护者准备下一版本时，请按 [`docs/releasing.md`](./docs/releasing.md) 的中文清单操作。创建 Release 会触发真实 npm 发布，必须在合并发布 PR、确认 npm environment 与版本未被占用后执行。

## License

[MIT](./LICENSE) © 2026 YouR.AI

FriendAIX 是独立开源项目，与 Anthropic、OpenAI 或 OpenCode/Anomaly 没有官方隶属或背书关系。Claude Code、Codex、OpenCode 及相关名称归各自权利人所有。
