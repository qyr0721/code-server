# code-server（分支版本）

本仓库是 [coder/code-server](https://github.com/coder/code-server) 的一个分支（fork），
基于 **code-server 4.146.0**（对应 VS Code 1.146.0）。

## 修改了什么

这个分支的目的只有一个：让 GitHub 登录状态在所有连接到同一台 code-server 的设备之间共享，
而不是像上游那样分开保存在每个浏览器里。

- **服务端共享密钥存储**（`src/node/routes/index.ts`）：新增三个需要鉴权的接口 ——
  `GET /__cs_secret`、`POST /__cs_secret` 和 `GET /__cs_secret_keys`，
  把 VS Code 的 secret 持久化到用户数据目录下的 JSON 文件（`shared-secrets.json`）中，
  而不是存在浏览器里。
- **工作台中的共享 GitHub 登录**（`patches/shared-github-auth.diff`）：
  `BaseSecretStorageService.get/set/delete/keys` 改为通过上述接口读写。
  这个补丁通过项目标准的 `quilt` 补丁序列应用（已追加到 `patches/series`）。
- **效果**：在任意一台设备上用 GitHub 登录后，其他连接到这台服务器的设备会自动使用同一个账号；
  在任意一台设备上退出登录，所有设备会一起退出。Git / PR 以及 Copilot 会话所使用的
  GitHub Accounts 面板同样生效。

除此之外，其余部分与上游完全一致。如需与上游同步，合并新的上游 tag，
再把上面提到的两处改动 rebase 到新版本上即可。

## 快速开始

```bash
# 1. 安装依赖
pnpm install

# 2. 应用补丁（若尚未应用）
quilt push -a

# 3. 构建
pnpm build

# 4. 启动
pnpm exec code-server
```

默认监听 `127.0.0.1:8080`，可通过 `~/.config/code-server/config.yaml` 修改密码、端口和绑定地址：

```yaml
bind-addr: 127.0.0.1:8080
auth: password
password: 你的密码
cert: false
```

## 目录说明

| 路径 | 说明 |
| --- | --- |
| `src/node/routes/index.ts` | 共享密钥接口（`/__cs_secret*`）的实现 |
| `patches/shared-github-auth.diff` | 工作台侧 secret 存储改走服务端的补丁 |
| `patches/series` | quilt 补丁序列 |
| `lib/vscode` | VS Code 源码（git submodule） |

## 许可

沿用上游协议，详见 [LICENSE](LICENSE) 与 [ThirdPartyNotices.txt](ThirdPartyNotices.txt)。
