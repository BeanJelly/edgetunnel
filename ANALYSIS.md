# Edgetunnel 项目深度分析文档

> 分析日期：2026-04-10
> 项目版本：2026-04-06 18:42:41
> 上游仓库：[cmliu/edgetunnel](https://github.com/cmliu/edgetunnel)

---

## 1. 项目概述

**edgetunnel** 是一个基于 Cloudflare Workers/Pages 平台的边缘计算网络隧道方案。它作为一个单文件 JavaScript 应用部署在 Cloudflare 的边缘网络上，提供网络流量代理与隧道功能。

### 核心定位

- **运行平台**：Cloudflare Workers / Cloudflare Pages
- **入口文件**：`_worker.js`（约 3520 行，单文件架构）
- **部署方式**：Workers 部署、Pages 上传部署、Pages + GitHub 部署
- **配套存储**：Cloudflare KV（键值存储）

### 技术栈

| 组件 | 技术 |
|------|------|
| 运行时 | Cloudflare Workers (V8 隔离环境) |
| 语言 | JavaScript (ES2020+) |
| 存储 | Cloudflare KV Namespace |
| 网络 | `cloudflare:sockets` (TCP connect API) |
| DNS | DoH (DNS-over-HTTPS) 自实现 |
| 加密 | Web Crypto API (MD5, AES-GCM) |
| CI/CD | GitHub Actions (上游同步) |

---

## 2. 项目结构

```
edgetunnel-main/
├── _worker.js          # 核心业务逻辑（3520行，单文件）
├── wrangler.toml       # Cloudflare Workers 配置文件
├── README.md           # 项目文档（部署教程、变量说明）
├── img.png             # 后台截图
├── LICENSE             # MIT 许可证
├── .gitignore          # Git 忽略规则
└── .github/
    └── workflows/
        └── sync.yml    # 上游仓库自动同步工作流
```

### 文件职责

| 文件 | 职责 |
|------|------|
| `_worker.js` | 唯一业务文件，包含全部代理逻辑、管理后台 API、订阅生成、协议解析 |
| `wrangler.toml` | Workers 部署配置（入口、兼容日期、KV 绑定） |
| `sync.yml` | Fork 仓库每日自动同步上游 `cmliu/edgetunnel` |

---

## 3. 架构分析

### 3.1 整体架构

```
┌─────────────────────────────────────────────────────┐
│              Cloudflare Workers 边缘节点              │
│                                                     │
│  ┌───────────────────────────────────────────────┐  │
│  │           _worker.js (fetch handler)          │  │
│  │                                               │  │
│  │  ┌─────────────┐  ┌─────────────┐           │  │
│  │  │ 路由分发器   │  │  认证系统   │            │  │
│  │  └──────┬──────┘  └──────┬──────┘           │  │
│  │         │                │                    │  │
│  │  ┌──────▼──────────────▼──────┐             │  │
│  │  │      请求处理模块           │              │  │
│  │  │  ┌──────┐ ┌──────┐ ┌────┐│             │  │
│  │  │  │  WS  │ │gRPC │ │XHTTP│              │  │
│  │  │  └──┬───┘ └──┬───┘ └─┬──┘│             │  │
│  │  └─────┼────────┼────────┼───┘             │  │
│  │        │        │        │                   │  │
│  │  ┌─────▼────────▼────────▼───┐             │  │
│  │  │     协议解析层             │              │  │
│  │  │  VLESS / Trojan / SS      │              │  │
│  │  └──────────┬─────────────────┘             │  │
│  │             │                                │  │
│  │  ┌──────────▼─────────────────┐             │  │
│  │  │     传输/代理层             │              │  │
│  │  │  TCP / UDP / SOCKS5 / HTTP │              │  │
│  │  └──────────┬─────────────────┘             │  │
│  │             │                                │  │
│  │  ┌──────────▼─────────────────┐             │  │
│  │  │   Cloudflare Sockets API   │             │  │
│  │  └────────────────────────────┘             │  │
│  │                                               │  │
│  │  ┌────────────────────────────┐             │  │
│  │  │   管理面板 API + 订阅系统   │             │  │
│  │  └────────────────────────────┘             │  │
│  └───────────────────────────────────────────────┘  │
│                                                     │
│  ┌──────────────────┐  ┌──────────────────┐        │
│  │  Cloudflare KV   │  │ 外部 Pages 静态   │        │
│  │  (config/log/cf) │  │ (前端管理面板)    │        │
│  └──────────────────┘  └──────────────────┘        │
└─────────────────────────────────────────────────────┘
```

### 3.2 请求路由

主入口 `fetch(request, env, ctx)` 根据请求特征进行路由分发：

```
请求进入
  ├── WebSocket 升级 → 处理WS请求()
  ├── POST + gRPC Content-Type → 处理gRPC请求()
  ├── POST + XHTTP 特征 → 处理XHTTP请求()
  ├── GET /version → 版本信息
  ├── GET /login → 登录页面（外部 Pages）
  ├── GET /admin/* → 管理后台（需 Cookie 认证）
  ├── POST /admin/config.json → 保存配置
  ├── POST /admin/cf.json → 保存 CF 凭证
  ├── POST /admin/tg.json → 保存 Telegram 配置
  ├── POST /admin/ADD.txt → 保存自定义优选 IP
  ├── GET /sub → 订阅生成（需 Token 认证）
  ├── GET /logout → 清除 Cookie
  ├── 其他 → 伪装首页（默认 / 请求返回伪装页面）
  └── HTTP → 301 重定向到 HTTPS
```

### 3.3 认证体系

项目实现了双重认证机制：

| 认证类型 | 机制 | 用途 |
|---------|------|------|
| **管理员认证** | Cookie-based（MD5 双重哈希） | 管理后台访问 |
| **订阅认证** | URL Token（MD5 双重哈希） | 订阅链接生成 |
| **协议认证** | UUID / 密码匹配 | 代理连接验证 |

认证流程：
1. 管理员密码通过环境变量 `ADMIN` 配置
2. 登录时密码通过 `MD5MD5()` 双重哈希验证
3. Cookie 中存储 `MD5MD5(UA + 加密秘钥 + 管理员密码)` 的哈希值
4. 协议层使用 UUID v4 格式进行用户身份验证

---

## 4. 核心功能模块

### 4.1 协议支持

| 协议 | 传输方式 | 实现状态 |
|------|---------|---------|
| VLESS | WebSocket / gRPC / XHTTP | 完整支持 |
| Trojan | WebSocket / gRPC / XHTTP | 完整支持 |
| Shadowsocks (SS) | WebSocket | 完整支持（AEAD 加密） |

**VLESS 协议解析**（`解析魏烈思请求()`）：
- 解析 VLESS 协议头部
- 支持 UUID 认证
- 支持命令类型（TCP/UDP）
- 解析目标地址（IPv4/IPv6/域名）

**Trojan 协议解析**（`解析木马请求()`）：
- SHA224 密码哈希验证
- 支持 CRLF 分隔的命令格式
- 地址类型自动检测

**Shadowsocks 实现**：
- 支持 AEAD 加密（AES-128-GCM、AES-256-GCM、ChaCha20-Poly-GCM）
- 自实现密钥派生（PBKDF2 替代方案）
- 盐值自动协商与加密状态管理

### 4.2 传输层实现

#### WebSocket 传输（`处理WS请求()`）

```
客户端 ←── WebSocket ──→ Workers ←── TCP Socket ──→ 目标服务器
```

- WebSocket 连接升级处理
- VLESS/Trojan/SS 协议数据解析
- 双向数据流转发
- UDP over DNS 转发（DNS 查询通过 TCP 转发到 8.8.4.4:53）

#### gRPC 传输（`处理gRPC请求()`）

- gRPC 帧解析（5 字节头 + payload）
- 发送队列管理（带刷新机制的批量发送）
- 长连接维持与重试机制

#### XHTTP 传输（`处理XHTTP请求()`）

- HTTP 请求/响应模式模拟长连接
- 分块传输编码处理
- 首包协议解析与地址提取

### 4.3 代理转发层（`forwardataTCP()`）

核心 TCP 转发逻辑，支持多种出站方式：

| 出站方式 | 函数 | 说明 |
|---------|------|------|
| 直连 | `connectDirect()` | 通过 CF Sockets 直连目标 |
| ProxyIP 反代 | `connectDirect()` + 反代数组 | 通过 CF 边缘节点代理 |
| SOCKS5 代理 | `socks5Connect()` | 标准 SOCKS5 协议连接 |
| HTTP 代理 | `httpConnect()` | HTTP CONNECT 方法 |
| HTTPS 代理 | `httpConnect(..., true)` | TLS 加密的 HTTP 代理 |

**连接策略**：
1. 优先直连目标
2. 直连失败后尝试代理
3. 支持白名单域名强制走代理
4. 支持全局代理模式

### 4.4 BYOB 优化流（`connectStreams()`）

高级数据流传输实现，使用 BYOB（Bring Your Own Buffer）读取器：

- **缓冲区大小**：512KB
- **单次读取上限**：64KB
- **高吞吐阈值**：50MB（触发慢速刷新模式）
- **快速刷新间隔**：2ms
- **慢速刷新间隔**：20ms
- **安全阈值**：缓冲区大小 - 单次读取上限

通过动态调整刷新间隔和缓冲区管理，优化大流量场景下的传输效率。

---

## 5. 管理系统

### 5.1 KV 存储结构

| KV Key | 内容 | 用途 |
|--------|------|------|
| `config.json` | 节点配置 JSON | 协议、路径、反代等全部配置 |
| `log.json` | 访问日志 JSON 数组 | 请求日志记录 |
| `cf.json` | Cloudflare API 凭证 | 流量统计查询 |
| `tg.json` | Telegram Bot 配置 | 消息通知 |
| `ADD.txt` | 自定义优选 IP 列表 | 优选 IP 管理 |

### 5.2 配置体系（`读取config_JSON()`）

默认配置结构：

```javascript
{
  TIME: "时间戳",
  HOST: "当前主机名",
  HOSTS: ["域名列表"],
  UUID: "用户 UUID",
  PATH: "/",
  协议类型: "vless",        // vless / trojan / ss
  传输协议: "ws",            // ws / grpc
  gRPC模式: "gun",
  TLS分片: null,             // Shadowrocket / Happ
  随机路径: false,
  ECH: false,
  SS: { 加密方式: "aes-128-gcm", TLS: true },
  Fingerprint: "chrome",
  反代: {
    PROXYIP: "auto",
    SOCKS5: { 启用, 全局, 账号, 白名单 },
    路径模板: { ... }
  },
  优选订阅生成: {
    local: true,
    本地IP库: { 随机IP, 随机数量, 指定端口 },
    SUB: null,
    SUBNAME: "edgetunnel",
    SUBUpdateTime: 3,
    TOKEN: "..."
  },
  订阅转换配置: { SUBAPI, SUBCONFIG, SUBEMOJI },
  TG: { 启用, BotToken, ChatID },
  CF: { Email, GlobalAPIKey, AccountID, APIToken, Usage }
}
```

### 5.3 管理面板 API

| 路由 | 方法 | 功能 | 认证 |
|------|------|------|------|
| `/login` | GET/POST | 登录页面与验证 | 无 |
| `/admin` | GET | 管理后台首页 | Cookie |
| `/admin/config.json` | GET/POST | 读取/保存配置 | Cookie |
| `/admin/init` | GET | 重置为默认配置 | Cookie |
| `/admin/log.json` | GET | 读取日志 | Cookie |
| `/admin/ADD.txt` | GET/POST | 读取/保存优选 IP | Cookie |
| `/admin/cf.json` | GET/POST | CF 凭证管理 | Cookie |
| `/admin/tg.json` | POST | Telegram 配置 | Cookie |
| `/admin/getCloudflareUsage` | GET | 查询 CF 流量用量 | Cookie |
| `/admin/getADDAPI` | GET | 验证优选 API | Cookie |
| `/admin/check` | GET | 代理可用性检测 | Cookie |
| `/sub` | GET | 订阅链接生成 | Token |

---

## 6. 订阅系统

### 6.1 订阅生成

订阅系统根据客户端 User-Agent 和 URL 参数自动选择输出格式：

| 参数/UA | 输出格式 |
|---------|---------|
| 默认 / `b64` / `base64` | Base64 混合格式 |
| `clash` / UA 含 `clash`/`meta`/`mihomo` | Clash YAML |
| `sb`/`singbox` / UA 含 `singbox`/`sing-box` | Sing-box JSON |
| `surge` / UA 含 `surge` | Surge 配置 |
| `quanx` / UA 含 `quantumult` | Quantumult X |
| `loon` / UA 含 `loon` | Loon 配置 |

### 6.2 优选 IP 系统

支持三种优选 IP 来源：

1. **本地随机 IP**：从 Cloudflare CIDR 段随机生成
   - 根据用户 ASN 选择对应运营商 CIDR
   - 支持 CMCC/CU/CT 运营商匹配
2. **自定义 IP 列表**：通过 KV 中的 `ADD.txt` 管理
3. **优选订阅生成器**：从外部订阅源获取

### 6.3 订阅配置热补丁

对生成的订阅配置进行运行时修改：

- **Clash 热补丁**（`Clash订阅配置文件热补丁()`）：修改节点参数、添加 gRPC UA、插入 DNS 规则
- **Sing-box 热补丁**（`Singbox订阅配置文件热补丁()`）：修改出站配置、添加路由规则
- **Surge 热补丁**（`Surge订阅配置文件热补丁()`）：修改节点参数

---

## 7. 网络功能

### 7.1 DNS 解析（`DoH查询()`）

自实现的 DNS-over-HTTPS 客户端：

- 手动构建 DNS wire format 查询报文
- 支持记录类型：A、NS、CNAME、MX、TXT、AAAA、SRV、HTTPS
- 通过 POST 方法发送 `application/dns-message` 请求
- 完整的 DNS 响应解析（含指针压缩处理）
- 默认使用 Cloudflare DoH (`https://cloudflare-dns.com/dns-query`)

### 7.2 ECH 支持（`getECH()`）

Encrypted Client Hello 查询：

- 通过 DNS HTTPS 记录（type 65）查询 ECH 配置
- 解析 SVCB/HTTPS rdata 中的 ECH 参数（key=5）
- 自动配置到订阅链接参数中

### 7.3 SOCKS5/HTTP 代理

- **SOCKS5**（`socks5Connect()`）：标准 SOCKS5 握手协议
- **HTTP CONNECT**（`httpConnect()`）：HTTP/1.1 CONNECT 代理
- **HTTPS CONNECT**：TLS 加密的 HTTP 代理

### 7.4 ProxyIP 反代

通过 Cloudflare 边缘节点代理出站连接：

- 支持多 ProxyIP 负载均衡（轮询）
- 自动 DNS 解析与缓存
- 连接失败自动切换备用 IP
- 兜底直连机制

---

## 8. 辅助功能

### 8.1 日志系统（`请求日志记录()`）

- 记录访问日志到 KV（`log.json`）
- 支持通过 `OFF_LOG` 环境变量关闭
- 支持调试日志（`DEBUG` 环境变量）
- 日志信息包含：访问 IP、请求类型、时间戳等

### 8.2 Telegram 通知

- 支持 Telegram Bot 消息推送
- 通过 KV 配置 Bot Token 和 Chat ID

### 8.3 Cloudflare 流量统计

- 通过 CF API 查询 Workers/Pages 请求量
- 支持多种认证方式（Email+API Key / Account ID+API Token / UsageAPI）
- 流量信息集成到订阅响应头

### 8.4 安全功能

- **Cookie 认证**：HttpOnly、24 小时过期
- **MD5 双重哈希**：密码和 Token 均使用 `MD5MD5()` 加固
- **敏感信息掩码**：`掩码敏感信息()` 对 API Key 等做脱敏显示
- **HTTP→HTTPS 重定向**：301 强制 HTTPS
- **路径伪装**：`随机路径()` 生成常见路径名隐藏节点特征

---

## 9. 环境变量

| 变量名 | 必填 | 默认值 | 说明 |
|--------|------|--------|------|
| `ADMIN` | 是 | - | 管理员密码 |
| `KEY` | 否 | 内置默认密钥 | 订阅路径密钥 |
| `UUID` | 否 | 由 ADMIN+KEY 派生 | 强制固定 UUID（v4 格式） |
| `PROXYIP` | 否 | CF 边缘节点自动 | 自定义反代 IP |
| `HOST` | 否 | 当前域名 | 多域名支持 |
| `PATH` | 否 | `/` | 节点路径 |
| `URL` | 否 | 伪装页面 | 默认主页伪装地址 |
| `GO2SOCKS5` | 否 | 内置白名单 | 强制走 SOCKS5 的域名 |
| `DEBUG` | 否 | `false` | 调试日志开关 |
| `OFF_LOG` | 否 | `false` | 关闭日志记录 |
| `BEST_SUB` | 否 | `false` | 开启优选订阅生成器模式 |

---

## 10. 代码质量评估

### 10.1 代码组织

| 指标 | 评估 |
|------|------|
| 单文件大小 | 3520 行，~177KB — 过大，建议模块化拆分 |
| 函数数量 | ~50+ 个命名函数 |
| 命名风格 | 中文变量名 + 英文函数名混合 |
| 注释密度 | 低，关键逻辑缺少注释 |
| 模块化 | 无，全部逻辑集中在单文件 |

### 10.2 安全关注点

| 项目 | 状态 | 说明 |
|------|------|------|
| 密钥存储 | 合理 | 通过环境变量和 KV 存储 |
| 密码哈希 | 可改进 | 使用 MD5（已废弃），建议迁移到 bcrypt/Argon2 |
| Cookie 安全 | 可改进 | 缺少 `Secure`、`SameSite` 属性 |
| CORS | 未配置 | 管理面板 API 无 CORS 限制 |
| 输入验证 | 部分 | 部分路径缺少严格验证 |
| 敏感信息 | 合理 | API Key 等做掩码处理 |

### 10.3 性能特征

| 项目 | 评估 |
|------|------|
| BYOB 流处理 | 高效，减少内存拷贝 |
| 连接超时 | 1000ms，合理 |
| KV 读取缓存 | 配置读取每次请求都需要 KV 查询 |
| 并发处理 | Workers 运行时自动管理 |
| DNS 缓存 | 无缓存机制，每次请求都查询 |

---

## 11. 部署架构

### 11.1 Workers 部署

```
GitHub Fork ──sync──→ 上游 cmliu/edgetunnel
     │
     ├── CF Pages (GitHub 连接)
     ├── CF Pages (上传 zip)
     └── CF Workers (手动粘贴)
```

### 11.2 wrangler.toml 配置

```toml
name = "v20251104"
main = "_worker.js"
compatibility_date = "2025-11-04"
keep_vars = true
# KV 绑定需手动配置
```

### 11.3 依赖服务

| 服务 | 用途 | 是否必需 |
|------|------|---------|
| Cloudflare Workers/Pages | 运行时平台 | 必需 |
| Cloudflare KV | 配置/日志存储 | 必需 |
| edt-pages.github.io | 前端管理面板静态资源 | 必需（外部） |
| Cloudflare DNS | DoH 解析 | 可选 |
| Telegram Bot | 通知推送 | 可选 |
| CF API | 流量统计查询 | 可选 |

---

## 12. 客户端适配

| 平台 | 推荐客户端 | 协议支持 |
|------|-----------|---------|
| Windows | v2rayN, FlClash, mihomo-party | VLESS/Trojan/SS |
| Android | ClashMeta, FlClash, v2rayNG | VLESS/Trojan/SS |
| iOS | Surge, Shadowrocket, Stash | VLESS/Trojan/SS |
| macOS | FlClash, mihomo-party, Surge | VLESS/Trojan/SS |

---

## 13. 项目特点总结

### 优势

1. **零服务器成本**：完全运行在 Cloudflare 免费套餐上
2. **单文件部署**：一个 `_worker.js` 文件包含全部功能，部署简单
3. **协议覆盖全面**：支持 VLESS、Trojan、Shadowsocks 三大协议
4. **传输方式多样**：WebSocket、gRPC、XHTTP 三种传输方式
5. **完整管理后台**：可视化配置、日志查看、流量统计
6. **自动订阅生成**：支持多种客户端格式的订阅输出
7. **优选 IP 系统**：支持运营商匹配、API 聚合、自定义列表
8. **ECH 支持**：前沿的加密客户端问候支持

### 局限

1. **单文件架构**：3520 行代码集中在单一文件，维护困难
2. **中文变量名**：降低国际化协作能力
3. **MD5 哈希**：密码学上已不安全，建议升级
4. **无测试覆盖**：缺少单元测试和集成测试
5. **无类型系统**：纯 JavaScript，缺少 TypeScript 类型保护
6. **KV 热路径**：每次请求都读取 KV，无内存缓存层
7. **外部 Pages 依赖**：前端面板托管在第三方，存在可用性风险

---

## 14. 文件引用索引

| 函数名 | 行号范围 | 功能 |
|--------|---------|------|
| `fetch()` (入口) | 12-398 | 主路由分发 |
| `处理WS请求()` | 923-1030 | WebSocket 代理 |
| `处理gRPC请求()` | 704-922 | gRPC 代理 |
| `处理XHTTP请求()` | 404-538 | XHTTP 代理 |
| `forwardataTCP()` | 1507-1625 | TCP 转发核心 |
| `connectStreams()` | 1672-1754 | BYOB 数据流转发 |
| `解析魏烈思请求()` | 1391-1435 | VLESS 协议解析 |
| `解析木马请求()` | 1332-1390 | Trojan 协议解析 |
| `处理SS数据()` | 1204-1330 | Shadowsocks 数据处理 |
| `SS派生主密钥()` | 1457-1475 | SS 密钥派生 |
| `SSAEAD加密/解密()` | 1493-1505 | SS AEAD 加解密 |
| `socks5Connect()` | 1779-1813 | SOCKS5 连接 |
| `httpConnect()` | 1815-1870 | HTTP/HTTPS 代理连接 |
| `DoH查询()` | 2407-2539 | DNS-over-HTTPS 客户端 |
| `getECH()` | 2541-2570 | ECH 配置查询 |
| `读取config_JSON()` | 2572-2775 | 配置初始化与读取 |
| `MD5MD5()` | 2366-2378 | 双重 MD5 哈希 |
| `Clash订阅配置文件热补丁()` | 1877-2093 | Clash 订阅修改 |
| `Singbox订阅配置文件热补丁()` | 2094-2280 | Sing-box 订阅修改 |
| `Surge订阅配置文件热补丁()` | 2281-2298 | Surge 订阅修改 |
| `请求日志记录()` | 2300-2354 | 日志记录 |
| `生成随机IP()` | 2777-2809 | 优选 IP 生成 |
| `随机路径()` | 2380-2386 | 路径伪装生成 |
| `掩码敏感信息()` | 2355-2364 | 敏感数据脱敏 |
| `批量替换域名()` | 2388-2405 | 订阅域名替换 |
| `请求优选API()` | 2871-2959 | 优选 API 聚合请求 |
