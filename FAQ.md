# 常见问题

## 启动

**端口被占用，起不来**

Vite 配置了 `strictPort: true`，`27840` 被占会直接报错而不是换端口。查是谁占着：

```powershell
Get-NetTCPConnection -LocalPort 27840,27841 -State Listen | Select-Object LocalPort,OwningProcess
Get-Process -Id <上面查到的PID>
```

常见元凶是上一次没退干净的服务进程，`Stop-Process -Id <PID> -Force` 之后重起。

**启动器点「启动」没反应 / 一直转圈**

先看日志：

```
launcher/launcher-out.log
launcher/launcher-err.log
```

最常见原因是**没有 Node**：启动器优先用 `runtime/node/node.exe`，没有就退回系统 `node`，两者都没有就 spawn 失败。装个 Node 22，或把便携 Node 放到 `runtime/node/`。

第二个原因是**证书缺失**：启动器不签证书，`certs/` 空着时 Vite 退回 HTTP，网关按 TLS 透传就进不去。先跑一次 `启动墨笺.ps1` 或 `node scripts/gen-cert.mjs`。

**改了 `server/api.ts` 没生效**

后端是 Vite 中间件，不热更。重启 dev 服务（重启 `启动墨笺.ps1`，或杀掉 27840 的进程重起）。

## 访问

**浏览器提示「你的连接不是私密连接」**

正常，自签证书。点「高级」→「继续前往」。想彻底消掉（仅 Windows 本机）：

```powershell
powershell -ExecutionPolicy Bypass -File scripts\install-cert.ps1
```

**手机连不上**

按顺序排查：同一 Wi-Fi？主机服务在跑？防火墙放行 27841？跑 `scripts\allow-lan-access.ps1` 最省事。不要用 `localhost` 在手机上试——那指向手机自己。

**换了 Wi-Fi 之后其它设备打不开**

主机 IP 变了。看 `启动墨笺.ps1` 打印的绿色地址，同时它会自动重签证书（地址变了 SAN 就不匹配）。

**只跑 `npm run dev` 时页面空白 / HMR 报错**

因为 HMR 配置指向 27841（`vite.config.ts` 里 `hmr: { protocol: 'wss', clientPort: 27841 }`）。开发时把网关也起起来：`node scripts/gateway.mjs`。

## 账户

**忘了注册口令**

管理员登录 → 管理面板 → 改「长期注册口令」。或者直接改 `data/settings.json` 的 `passcode`（改完要重启服务）。

**忘了管理员密码**

`data/管理员初始密码.txt` 只有首次生成那一份，之后只有哈希，找不回来。最稳的办法是**先备份整个 `data/`**，然后停服务、从 `data/users.json` 里删掉 admin 那条记录，重启——会自动重建 admin 并写出新的 `data/管理员初始密码.txt`。注意原 admin 名下的文档会挂在旧 id 上，等于失联，所以删之前一定要备份。

**能给某个用户重置密码吗**

当前没有这个接口。变通做法：管理员删掉该账户，用一次性邀请码让他重新注册。

**1 GiB 用满了怎么办**

删掉不需要的文档，或让管理员把配额代码改大（`server/api.ts` 里的 `QUOTA_BYTES`），后者要重启服务。

## 分享

**别人打开分享链接 404**

三种可能：已收回、文档被删了、或者对方访问的不是主机地址（链接里写的是 `localhost` 时只在主机自己机器上有效）。

**分享链接要不要密码**

不支持。链接本身就是凭证，8 位 token 只是短链，别用来分享敏感内容。详见 [[分享与二维码|Sharing]]。

## 数据

**能不能多台电脑共用一套文档**

可以让别的电脑用浏览器访问主机，共享同一份数据。但**不要**把 `data/` 放到同步盘让两台机器同时读写，JSON 没有锁，会互相覆盖。

**从 GitHub 下载后我的老文档没了**

预期行为。`data/` 不入库，新克隆的仓库是全新实例。把旧机器的 `data/` 复制过来即可，详见 [[数据与安全|Data-and-Security]]。

**能不能部署到 Linux 服务器 / Docker**

技术上可以（Node + 两个端口），但没有现成的 Dockerfile 和 systemd 单元，也没有反代配置；`.ps1` 脚本是 Windows 专用的。想这么用需要自己补一层部署，且要重新考虑公网暴露带来的风险。

## 项目

**有 LICENSE 吗**

有，**MIT**。见仓库根目录 `LICENSE`，版权行是 `Copyright (c) 2026 hwwclc`。可以自由使用、修改、商用、再分发，只要在副本里保留版权声明和这段许可声明；出问题作者不承担担保责任。

**为什么仓库里没有 exe**

`release/` 被 `.gitignore` 排除，安装包单个体积 80 MB 上下，不适合放 Git 历史。官方包放在 [Releases](https://github.com/hwwclc/markdown-editor/releases/latest)；想自己出包就 `npm run dist:win`。

---

没找到答案就去 <https://github.com/hwwclc/markdown-editor/issues> 提一个。
