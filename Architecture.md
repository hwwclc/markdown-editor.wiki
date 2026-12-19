# 架构说明

## 一句话

**一个 Vite dev server 装了后端中间件**，前面挂一个 TCP 网关做 TLS 透传，外面套一层 Electron 壳。没有数据库、没有框架级后端进程，数据全在 JSON 文件里。

## 请求链路

```
浏览器 / Electron
      │  https://<host>:27841
      ▼
scripts/gateway.mjs          ← 首字节 0x16 判定 TLS，否则 301 跳 https
      │  TLS 透传（不解密）
      ▼
Vite dev server  127.0.0.1:27840
      ├── 静态资源 / SPA 路由（React + vite-plugin-react）
      └── /api/*  →  server/api.ts 的 connect 中间件
                        │
                        ▼
                    data/*.json
```

关键点：网关**不做 TLS 终结**，证书由 Vite 拿着用。所以证书必须是合法的自签证书链，网关只是搬运字节。这样省掉了一堆 Node `https` 配置，代价是网关不能做任何应用层的事情。

## 技术栈

| 层 | 选型 |
| --- | --- |
| 前端 | React 19 + TypeScript + Vite 8 |
| 样式 | Tailwind CSS v4 + shadcn/ui |
| Markdown | react-markdown + remark-gfm / remark-math + rehype-katex / rehype-highlight + Mermaid |
| 状态 | Context + 自定义 store（`auth-store` / `sync-store` / `editor-store`） |
| 后端 | Vite 中间件（`server/api.ts`），Node 内置 `crypto`（scrypt 哈希） |
| 存储 | JSON 文件（`data/`） |
| 桌面 | Electron 33 + electron-builder |
| 端口 | 内部 27840，对外 27841 |

## 目录职责

```
server/api.ts                 账户、文档同步、分享、管理员接口，全部 /api 下
scripts/gateway.mjs           27841 网关：TLS 透传 / HTTP 301
scripts/gen-cert.mjs          自签证书签发与校验（--check 只检查）
scripts/install-cert.ps1      把根证书装进 Windows 受信任存储
scripts/allow-lan-access.ps1  加一条入站 TCP 27841 防火墙规则
scripts/assemble-desktop.mjs  桌面产物组装
src/pages/HomePage/           主界面：侧边栏 / 编辑 / 预览 / 大纲 / 状态栏
src/pages/SharePage/          公开只读分享页（/share/:token）
src/components/AdminPanel.tsx 管理面板
src/components/ShareDialog.tsx 分享弹窗（链接 + 二维码 + 收回）
src/lib/auth-store.ts         接口封装、token 存取
src/lib/sync-store.ts         快照同步、配额统计
src/lib/editor-store.ts       本地文档模型与 localStorage 持久化
electron/main.cjs             桌面壳（mojian:// 协议）
launcher/main.cjs             服务启动器（探测端口、spawn 进程）
```

## 同步协议

不是逐字符的实时协同，而是**整篇快照 + 版本号合并**：

1. 前端每次改动在本地更新文档，标脏
2. 攒一小会儿后 `POST /api/docs/sync`，把当前所有文档和「已删除 id + 时间」一起推上去
3. 服务端按 `updatedAt` 判新旧，取并集写盘，回一个权威快照 `{ rev, docs, deleted }`
4. 前端用返回的快照覆盖本地（自己更新的那篇以自己为准）

删除不是真删，留一条 30 天的**墓碑**（`deleted[id] = deletedAt`），避免「A 设备删了，B 设备还拿着旧的又推回来」。

## 中间件挂载方式

`vite.config.ts` 里：

```ts
function apiPlugin(): Plugin {
  return {
    name: 'mojian-api',
    apply: 'serve',
    configureServer(server) {
      server.middlewares.use('/api', createApiMiddleware(path.resolve(import.meta.dirname)));
    },
  };
}
```

所以：

- `createApiMiddleware(rootDir)` 拿到的 `req.url` **不带** `/api` 前缀
- 存储根目录就是工程根，`data/` 在根下
- 改完 `server/api.ts` 必须重启 dev 服务，中间件不热更

## 认证

- 密码：`scrypt(password, salt)`，salt 16 字节随机，`users.json` 只存 salt + hash
- 会话：登录时 `crypto.randomBytes(32).toString('hex')` 生成 64 位 token，`sessions.json` 记录 `{ userId, createdAt, expiresAt }`，TTL 30 天
- 请求头 `Authorization: Bearer <token>`，每次请求都过 `authenticate()`
- 前端 token 存在 `localStorage`（键名带命名空间前缀）

## 为什么不用数据库

JSON 文件的好处是「看得见、能备份、复制就能迁机器」；代价是没有事务、没有并发保护、全量读写。当前实现适合「一台机器、几个人」，不适合多人高频同时写。

## 相关页面

- 数据文件逐个说明 → [[数据与安全|Data-and-Security]]
- 打包细节 → [[桌面版与打包|Desktop-Build]]
