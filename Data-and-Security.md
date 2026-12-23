# 数据与安全

## 数据都在 `data/`

没有任何云端。运行时数据全部落在工程根目录的 `data/`，纯 JSON：

| 文件 | 内容 | 能不能删 |
| --- | --- | --- |
| `data/users.json` | 账户列表：用户名、角色、salt、hash、注册/末次登录时间 | 不能，删了账号全没 |
| `data/sessions.json` | 会话令牌 → 用户 id，有效期 30 天 | 可以，删了所有人重新登录 |
| `data/docs/<userId>.json` | 每个账户一份文档快照：`rev`、`docs`、`deleted` 墓碑 | 不能，删了文档全没 |
| `data/settings.json` | 注册口令 + 一次性邀请码列表 | 不能，口令会重新随机生成 |
| `data/shares.json` | 分享记录：`token → { userId, docId, createdAt }` | 可以，删了所有分享链接失效 |
| `data/注册口令.txt` | 首次随机生成的注册口令提示 | 可以，改完口令就能删 |
| `data/管理员初始密码.txt` | 首次生成的管理员初始密码（仅此一次，之后只有哈希） | 可以，改完密码就能删 |
| `data/docs.legacy.json` | 老版本全局 `docs.json` 的备份，升级时自动改名保留 | 可以，确认数据都在就别留 |

另外 `certs/` 里是自签证书：

| 文件 | 敏感度 |
| --- | --- |
| `mojian-key.pem` | **私钥，属于机密**，泄露等于证书被冒用 |
| `mojian-cert.pem` | 公开证书，无妨 |
| `mojian-ca.crt` | 自签根证书，给别人装信任时才需要 |
| `meta.json` | 地址指纹，无敏感信息 |

## 这些都不会进仓库

`.gitignore` 明确排除：

```
data/          certs/         release/       runtime/
node_modules/  dist/          *.log          .
```

所以从 GitHub 克隆下来的仓库是**干净的**：没有账号、没有文档、没有私钥、没有真实口令。首次启动会自己生成一套新的。

如果你 fork 后要提交自己的改动，提交前跑一下自查：

```bash
git status --short --ignored | Select-String -Pattern 'data|certs'
git diff --cached --name-only | Select-String -Pattern '^(data|certs)/'
```

两条都应该是空的。

## 备份

停服务后整目录复制，最省事：

```powershell
# 先停掉 27840 / 27841
Copy-Item -Recurse D:\AI\markdown-editor\data   D:\备份\mojian-data-2026-12-19
Copy-Item -Recurse D:\AI\markdown-editor\certs  D:\备份\mojian-certs-2026-12-19
```

只想备份内容，`data/docs/` 是核心，`users.json` 和 `settings.json` 丢了就得重建账号。

## 迁到另一台机器

1. 停掉旧机器的服务
2. 新机器把源码准备好（`npm install`）
3. 复制旧机器的 `data/` 到新机器工程根
4. 想保留原来的 HTTPS 地址和已装证书，连 `certs/` 一起复制；不复制也行，会重新签，但所有设备要重新过一次证书提示
5. 起服务，用原来的账号登录

注意：**不要两台机器同时跑同一份 `data/`**（比如放在共享盘上），JSON 没有锁，会互相覆盖。

## 安全边界，逐条说清楚

| 事实 | 影响 |
| --- | --- |
| 密码 `scrypt` 加盐哈希 | 拿到 `users.json` 也不能直接看出密码，但弱密码仍可被暴力猜 |
| 会话令牌是明文存 `sessions.json` | 能读这个文件的人可以冒充登录 |
| **管理员能读所有账户的文档正文** | 这是设计上的信任模型，不是 bug；多人共用要清楚这一点 |
| 分享 token 只有 8 位 | 可枚举，只适合分享不敏感内容 |
| 数据**不加密**落盘 | 磁盘被别人拿到就等于数据泄露，需要的话自己用 BitLocker / VeraCrypt |
| `27841` 对外开放 | 同网段任何人都能打开登录页；不要把端口直接映射到公网 |
| 自签证书 | 浏览器警告是常态，不代表被攻击，但也没法用证书证明「这就是你的服务」 |

## 公开仓库的几点提醒

- 仓库是 **Public**，代码、`server/api.ts`、网关逻辑都公开可读
- 代码里**不含**任何默认口令；初始口令一律运行时随机生成
- 仍然建议：**不要**把自己机器的 `data/`、`certs/` 提交上去，也不要贴截图里带真实 token / 口令的内容
- 许可证是 **MIT**（仓库根目录 `LICENSE`，版权行 `Copyright (c) 2026 hwwclc`），可自由使用、修改、分发，保留版权与许可声明即可

## 相关页面

- 账户与口令机制 → [[账户与配额|Accounts-and-Quota]]
- 分享的风险 → [[分享与二维码|Sharing]]
- 局域网暴露面 → [[局域网与多设备|LAN-Access]]
