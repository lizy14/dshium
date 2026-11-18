# 企业受管理 Windows 设备配置

本文面向获准使用 DSH / Ium 的企业设备，说明网络、包源和本地数据配置。它不是软件批准、企业政策声明或已发布安装包的证明。组织地址、认证、设备路径和账号状态只留在本地；下文 `npm.example.com` 是占位域名，必须替换为管理员提供的地址。

## 1. 先区分安装版本与策略范围

- 官方 DSH 与 Ium 不共享默认数据目录。Ium 默认使用 `%USERPROFILE%\.dsh-ium`，官方 DSH 使用 `%USERPROFILE%\.dsh`。以实际启动的安装版本为准，不要从旧目录推断当前插件、账号或模型。
- Ium 的 `work-no-deepseek` 策略禁止应用受控传输访问 `deepseek.com`、`deepseeksvc.com` 及其子域，并关闭已知的相关请求生产者。它不是所有企业设备的通用政策，也不自动适用于家用设备。
- 未签名构建可能被企业执行策略拒绝。通过组织的软件审核与分发流程处理，不降低 Defender、签名校验或沙箱保护。
- 仓库目前没有已完成资格验证的公开安装器；源码测试通过不代表任意本机构建获准部署。

策略范围与限制见 [policy.md](policy.md)，官方各个独立开关见 [upstream-controls.md](upstream-controls.md)。

## 2. npm proxy：registry，不是通用网络代理

企业 npm proxy 是兼容 npm 协议的 **registry 基地址**，可包含 `/npm/` 等路径前缀。它不能替代 HTTP CONNECT 代理，也不能作为 Electron 更新 feed。

先向管理员取得获准的 HTTPS registry，保留其完整路径。不要因公共 npm 或镜像被拦截就切换到另一个未获准的源。

### Ium 启动配置

在启动目标 Ium 之前设置环境变量。例如，在同一个 PowerShell 进程中：

```powershell
$env:IUM_NPM_REGISTRY = 'https://npm.example.com/npm/'
$iumExe = 'C:\Apps\DSH Ium\DSH Ium.exe' # 替换为已审核安装的实际路径
& $iumExe
```

先正常退出已有 Ium 进程；已运行实例不会因另一个终端修改环境而更新配置。需要从桌面快捷方式启动时，可将地址持久化到当前用户环境，再从继承了新环境的进程启动：

```powershell
[Environment]::SetEnvironmentVariable(
  'IUM_NPM_REGISTRY', 'https://npm.example.com/npm/', 'User'
)
```

环境变量只放地址，不放用户名、密码、token 或带认证的 URL。

当前仓库的 Desktop 启动实现按以下顺序选取 registry：

1. `IUM_NPM_REGISTRY`。
2. 继承的 `npm_config_registry` / `NPM_CONFIG_REGISTRY`。
3. 用户 npm 配置中的普通 `registry=` 行，再到 global npm 配置。

它只采用地址，不复制 npm 认证字段；会向 Host 环境传递 npm registry，并在隔离 home 的 `.env` 和 Desktop profile 的 `.npmrc` **不存在时**创建相应文件。已有文件不覆盖。代码见 [ium-identity.mjs](../overlays/desktop/ium-identity.mjs)。

### 已有 profile 与独立 CLI

已有 profile 可能仍保存旧地址。完全退出应用后，按实际 home / profile 用 npm 修改单个键，不要用整份示例覆盖现有 `.npmrc`：

```powershell
$registry = 'https://npm.example.com/npm/'
$homeDir = Join-Path $env:USERPROFILE '.dsh-ium'
$profileDir = Join-Path $homeDir 'profiles\desktop'
npm --userconfig "$profileDir\.npmrc" config set registry "$registry" --location=user
npm --userconfig "$profileDir\.npmrc" config get registry
```

以上目录必须已经存在；若使用 `IUM_DSH_HOME`、官方 DSH 或另一个 profile，替换为对应目录。独立 CLI / Web 的包管理也要采用获准 registry，不能假设 Desktop 配置会影响另一套安装或 profile。

部分插件会直接从 `npm_config_registry` 环境变量获取模型目录，不读取 `.npmrc`。例如旧版 `@inventec/dsh-copilot-auth` 的目录刷新实现采用这种方式。因此“插件安装能用企业源”不等于“模型目录刷新也用了该源”。Ium 当前启动代码会设置该环境变量；官方 DSH 或旧启动器需核对自身版本，必要时在受支持的启动环境设置：

```powershell
$env:npm_config_registry = 'https://npm.example.com/npm/'
```

不要把 `DSH_*`、`NODE_OPTIONS` 或 TLS 信任设置随意写进 DSH 自动发现的 `.env`；启动环境和应用环境文件有不同的允许项。

registry 元数据中的 tarball、重定向、Git 依赖、原生组件和 Electron 下载仍可能指向其他主机。包管理认证按组织标准单独配置，不能把认证文件提交仓库，也不能只因 registry 可访问就认定全部依赖可下载。

## 3. 分开处理四条联网链路

| 链路 | 配置与注意事项 |
|---|---|
| 插件安装 / 更新 | 目标 profile 的包管理配置及获准 npm registry；安装后还要核对 bundle 是否启用 |
| Copilot 登录 / 推理 | 获准的 GitHub OAuth 和 Copilot 服务、账号订阅与组织授权；不是 npm proxy 提供的能力 |
| 插件模型目录刷新 | 取决于插件实现，可能另读 registry 环境变量；目录条目不保证账号实际可用 |
| Desktop 更新 | 独立的更新 feed / mandatory-update 协议，不能替换成 npm registry；Ium work 构建关闭相关查询 |

浏览器能登录 GitHub，不证明 Host 的模型请求、插件目录下载或资产 CDN 全部可用。按失败链路检查；不要为了验证而主动请求已被策略禁止的域名。

## 4. 隐私与后台请求不是一个总开关

官方的 `DSH_TELEMETRY_DISABLED` 不能单独关闭全部产品统计、Session-log、插件清单贡献及 Desktop 更新。Ium work 的最终部署层分别关闭：

- `session-log-deepseek.enabled`。
- `plugin-package-inventory-deepseek.enabled`。
- `session-telemetry-otel.mode`，设为 `DISABLED`。
- `product-analytics.enabled`。
- DeepSeek 模型、账号、搜索、自动 onboarding 和反馈入口。

具体值见 [work.cordis.yml](../profiles/work.cordis.yml)。更新查询和早期传输限制另由代码补丁 / preload 实现，不能用普通插件或一个环境变量代替。应用策略不约束任意外部程序、恶意插件或所有自定义传输。

## 5. 插件、Remote 与账号

- 先确认正在运行的 home、profile 和已启用的 `dsh.profile.bundles`，再选择匹配版本的安装说明。Ium CLI 应使用该安装包的受控入口，不要回退到另一套官方 CLI 操作 Ium 数据。旧本地启动器可能限制插件修改，使用其支持的 GUI；新打包 CLI 的范围见 [cli.md](cli.md)。
- Copilot 授权应使用获准账号和插件 / 内置入口；需要时完成组织 SSO。不要复制其他机器的 token，也不要把模型目录列表当成订阅或模型访问保证。
- Remote 的 relay、设备配对、工作区访问和可选终端能力须单独符合组织要求。端到端加密或使用非 DeepSeek 域名，并不自动意味着获准接入工作设备。
- 不公开 Remote 密钥、配对材料、账号缓存或含业务内容的日志。不要把本机插件版本和定制包路径写成所有人的安装前提。

## 6. 本地目录、pnpm 与迁移

源码、构建、缓存和临时文件使用非 OneDrive 同步目录。不要将整个用户 home 当作构建输入；已有数据迁移按 [upgrades-and-data.md](upgrades-and-data.md) 在进程完全退出后进行，保留可恢复副本。

所审查的 Desktop profile 默认采用以下 pnpm workspace 配置；这是上游默认，不是企业特有补丁：

```yaml
packages:
  - .
nodeLinker: hoisted
autoInstallPeers: false
```

`hoisted` 避免将 pnpm 默认隔离链接布局当作运行前提，不是绕过企业权限的开关。迁移后若包管理器报告 store / layout 不匹配，应先检查 `.modules.yaml` 等元数据是否仍引用旧 home；不要立即删除依赖树、开启开发者模式或以管理员权限重装。不要覆盖已有 workspace 配置来“修复”一个未定位的问题。

## 7. 被拦截时保留证据

Defender 的网络防护可能表现为 TLS 握手失败。可只读查看近期事件：

```powershell
Get-WinEvent -FilterHashtable @{
  LogName = 'Microsoft-Windows-Windows Defender/Operational'
  Id = 1126
  StartTime = (Get-Date).AddDays(-1)
} -MaxEvents 20 | Select-Object TimeCreated, Id, Message
```

事件可能包含内部路径或地址，分享前脱敏。没有 1126 事件也不证明网络正常。只有确认为证书信任问题时，才按组织要求配置受信任 CA / 对应运行时；不要关闭 TLS 校验、使用 `strict-ssl=false`、设置 `NODE_TLS_REJECT_UNAUTHORIZED=0` 或绕过 Defender。

本文基于仓库固定上游版本的实现与本地运维经验整理；它不是组织完整 allowlist / denylist，也不包含内部服务地址。
