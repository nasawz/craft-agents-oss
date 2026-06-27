# Craft Agents OSS — 本地开发启动指南

> 适用环境：macOS（Apple Silicon），中国大陆网络，已有代理（HTTP 代理 `127.0.0.1:7893`）

---

## 一、环境前提

| 工具 | 状态 | 说明 |
|------|------|------|
| Bun | ✅ 已安装 | `~/.bun/bin/bun`，版本 1.3.4 |
| Node | ✅ 系统自带 | v22.22.0 |
| Electron | 首次需手动下载 | 见下方步骤 |
| HTTP 代理 | 必须 | 用于下载 npm 包和 Electron 二进制 |

---

## 二、首次初始化（只做一次）

### 1. 安装 npm 依赖

**关键：只用 HTTP 代理，不要同时设置 SOCKS5（`all_proxy`），否则包完整性校验会失败。**

```bash
export HTTP_PROXY=http://127.0.0.1:7893 HTTPS_PROXY=http://127.0.0.1:7893 \
       http_proxy=http://127.0.0.1:7893 https_proxy=http://127.0.0.1:7893
unset all_proxy ALL_PROXY

cd /Users/wangzhe/work/poc/craft-agents-oss
bun install --verbose
```

> **注意**：此项目有多个大体积包（`@earendil-works/pi-coding-agent` ~55MB、`@github/copilot-darwin-arm64` ~55MB、`app-builder-bin` ~72MB 等），首次安装通常需要 **20-30 分钟**，请耐心等待，不要中途中断（中断会导致 `node_modules` 结构不完整，`.bin` 目录丢失，后续需要彻底重装）。加上 `--verbose` 可以看到实时下载进度确认没有卡死。

### 2. 下载 Electron 二进制

`bun install` 完成后，Electron 二进制**不会自动下载**（Node fetch 不走系统代理）。需用 `curl` 手动下载：

```bash
ELECTRON_DIR="node_modules/electron"
VERSION="42.5.0"
ZIP="/tmp/electron-v${VERSION}-darwin-arm64.zip"

curl -L --proxy http://127.0.0.1:7893 \
  -o "$ZIP" \
  "https://github.com/electron/electron/releases/download/v${VERSION}/electron-v${VERSION}-darwin-arm64.zip"

rm -rf "${ELECTRON_DIR}/dist"
mkdir -p "${ELECTRON_DIR}/dist"
unzip -q "$ZIP" -d "${ELECTRON_DIR}/dist"

# 写入版本和路径文件（不能有换行符！）
printf "v${VERSION}" > "${ELECTRON_DIR}/dist/version"
printf "Electron.app/Contents/MacOS/Electron" > "${ELECTRON_DIR}/path.txt"
```

验证是否成功：

```bash
ls node_modules/electron/dist/Electron.app/Contents/MacOS/Electron
# 应输出文件路径，无报错
```

### 3. 配置环境变量文件

```bash
cp .env.example .env
```

`.env` 中的字段**大多是可选的**，不需要填 API Key（AI 提供商在应用 UI 内配置）。`CRAFT_MCP_URL` / `CRAFT_MCP_TOKEN` 保留占位值即可。

---

## 三、日常启动

### 启动开发模式（热重载）

```bash
export HTTP_PROXY=http://127.0.0.1:7893 HTTPS_PROXY=http://127.0.0.1:7893 \
       http_proxy=http://127.0.0.1:7893 https_proxy=http://127.0.0.1:7893
unset all_proxy ALL_PROXY
export CRAFT_CONFIG_DIR="/Users/wangzhe/work/poc/craft-agents-oss/.craft-agent-dev"

cd /Users/wangzhe/work/poc/craft-agents-oss
bun run electron:dev
```

首次启动约 1 分钟（构建 MCP 子进程、WhatsApp worker、main 进程）。后续热重载极快。

> **为什么要设置 `CRAFT_CONFIG_DIR`？**
> 本机已安装 `/Applications/Craft Agents.app`，它会持有 `~/.craft-agent/.server.lock`。
> 若不指定独立配置目录，开发版会因"另一实例已运行"而启动失败。
> `.craft-agent-dev` 目录已被 `.gitignore` 排除，是开发版的独立数据目录。

### 验证启动成功

终端出现以下日志即表示正常：

```
VITE v6.4.1  ready in XXXX ms
  ➜  Local:   http://localhost:5173/
…
Craft Agent server listening on ws://127.0.0.1:XXXXX
App initialized successfully
```

---

## 四、配置 AI 提供商（无需 Anthropic Key）

应用启动后在 **Settings → AI Connections** 中添加，推荐方案：

| 方案 | Endpoint | Key | 适合场景 |
|------|----------|-----|----------|
| **OpenRouter**（推荐） | `https://openrouter.ai/api` | OpenRouter API Key | 访问 Claude / GPT / Gemini 等 |
| **Ollama（本地）** | `http://localhost:11434` | 无需 Key | 完全离线免费 |
| **GitHub Copilot** | — | OAuth 登录 | 已有 Copilot 订阅 |
| **国内中转 API** | 自定义 URL | 自定义 Key | 兼容 Anthropic API 格式即可 |

连接类型选 **"Claude / Anthropic API Key"**，填入对应 endpoint 和 Key 即可。

---

## 五、常见问题

### Q: `bun install` 报 `Integrity check failed for tarball`

**原因**：同时设置了 `all_proxy=socks5://...`，导致 SOCKS5 与 HTTP 代理冲突。

**解法**：

```bash
unset all_proxy ALL_PROXY
# 只保留 HTTP_PROXY 和 HTTPS_PROXY，重新运行
bun pm cache rm
bun install --verbose
```

### Q: 启动时报 `Could not resolve: "jiti/static"` / `"@smithy/core/client"` 等子路径

**原因**：`bun install` 中途被中断，导致部分包安装的是旧版本（缺少新增的子路径导出），且 `node_modules/.bin` 目录不存在（`bun install` 从未完整跑完一次）。

**解法**：必须让 `bun install` 完整跑完一次（20-30分钟），不要中断：

```bash
export HTTP_PROXY=http://127.0.0.1:7893 HTTPS_PROXY=http://127.0.0.1:7893 \
       http_proxy=http://127.0.0.1:7893 https_proxy=http://127.0.0.1:7893
unset all_proxy ALL_PROXY
bun install --verbose
```

### Q: 启动报 `Electron failed to install correctly`

**原因**：Electron 二进制未下载，`node_modules/electron/dist/` 为空。

**解法**：重新执行上方「下载 Electron 二进制」步骤。

### Q: 启动报 `spawn ... ENOENT`（路径含换行符）

**原因**：手动写 `path.txt` 时用了 `echo`，产生了末尾换行。

**解法**：

```bash
printf "Electron.app/Contents/MacOS/Electron" > node_modules/electron/path.txt
```

### Q: 启动报 `Another server instance is already running`

**原因**：`/Applications/Craft Agents.app` 正在运行，持有锁文件。

**解法**：设置独立配置目录（见上方启动命令），或先退出已安装的 App 再启动。

### Q: 更新依赖后 Electron 需要重新下载

每次 `bun install` 更新 `electron` 版本后，需重新执行手动下载步骤，版本号改为新版本号。

---

## 六、项目结构速览

```
craft-agents-oss/
├── apps/
│   ├── electron/      # 桌面主应用（Electron + React + Vite）
│   ├── cli/           # 命令行客户端
│   ├── webui/         # 浏览器 Web UI（连接无头服务器）
│   └── viewer/        # Session 分享查看器
├── packages/
│   ├── shared/        # 核心业务逻辑（Agent、Auth、Sources）
│   ├── server-core/   # WebSocket RPC 服务器基础设施
│   ├── server/        # 独立无头服务器入口
│   ├── ui/            # 共享 React 组件
│   └── ...            # 其他子包
├── scripts/           # 构建 / 开发脚本
├── .craft-agent-dev/  # 开发版运行时数据（独立于已安装 App）
└── .env               # 本地环境变量（不提交）
```

---

## 七、其他常用命令

```bash
# 类型检查
bun run typecheck:all

# 构建生产包
bun run electron:start

# 启动无头服务器（不需要 Electron）
CRAFT_SERVER_TOKEN=$(openssl rand -hex 32) bun run server:start

# Web UI 开发（连接无头服务器）
bun run webui:dev   # http://localhost:5175

# 组件 Playground
bun run playground:dev  # http://localhost:5173
```
