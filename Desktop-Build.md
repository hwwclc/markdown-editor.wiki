# 桌面版与打包

墨笺的桌面形态是三层，别搞混：

| 层 | 文件 | 干什么 |
| --- | --- | --- |
| 桌面壳 | `electron/main.cjs` | 用 `mojian://` 协议加载前端产物，就是一个专用浏览器窗口 |
| 服务启动器 | `launcher/main.cjs` | 独立小窗，负责探测/启停后台服务，然后打开网页 |
| 服务本体 | `scripts/gateway.mjs` + Vite | 真正跑接口和页面，仍然是 Node 进程 |

换句话说：**装成 exe 之后，服务还是在你本机跑的**，数据还是在本机的 `data/`。桌面版没有把后端塞进 Electron 进程。

## 打前端产物

```bash
npm run build:desktop
```

输出在 `dist/desktop-app`，是桌面壳加载的那份静态页面。

## 打 exe

```bash
npm run dist:win
```

等价于 `npm run build:desktop && electron-builder --win --config electron-builder.yml`，产物在 `release/`：

- `墨笺-安装版-x.y.z.exe` —— NSIS 安装包
- `墨笺-便携版-x.y.z.exe` —— 免安装，解压即用

本地打包出来是中文文件名；官方 [Releases](https://github.com/hwwclc/markdown-editor/releases/latest) 上的附件为了链接兼容改成了 `Mojian-Setup-x.y.z.exe` 与 `Mojian-Portable-x.y.z.exe`，内容一致。

`electron-builder.yml` 里刻意关掉了签名与 rcedit 改写（`signAndEditExecutable: false`），原因是本机没有代码签名证书、rcedit 在部分环境会因权限失败。副作用是未签名的 exe 首次运行可能被 SmartScreen 拦一下，点「更多信息」→「仍要运行」。

## 启动器怎么工作

`npm run launcher`（或安装包里那个「墨笺服务启动器」）会打开一个 440×560 的小窗，上面三个按钮：启动 / 停止 / 打开。背后的逻辑：

1. 用 `net.createConnection` 探 `27840` 和 `27841`，判断服务是否在跑
2. 启动时**直接 spawn 两个 Node 脚本**，不走 `npm`：
   - `scripts/gateway.mjs`
   - `node_modules/vite/bin/vite.js --port 27840`
3. 每 500 ms 探一次，两个端口都通了才算启动成功，最多等 30 秒
4. 停止时用 PowerShell 找占用 `27840/27841` 的进程并 `Stop-Process`，再回收自己 spawn 的子进程

日志在同一目录：`launcher/launcher-out.log`、`launcher/launcher-err.log`。

## 为什么要自带 Node

启动器早期版本用 `npm run dev`，在没装 Node 的机器上直接失败（`PATH` 里找不到 `node`/`npm`）。现在的做法是：

```js
const BUNDLED_NODE = path.join(PROJECT_DIR, 'runtime', 'node', 'node.exe');
const nodeExec = fs.existsSync(BUNDLED_NODE) ? BUNDLED_NODE : 'node';
```

`runtime/node/` 是便携 Node（22.x），有就直接用，没有就退回系统 `node`。这个目录被 `.gitignore` 排除，所以从 GitHub 克隆的仓库里**没有**它——用启动器前得保证系统装了 Node，或者自己把便携 Node 放进 `runtime/node/`。

`启动墨笺.ps1` 里同样的逻辑：`runtime\node` 存在就插到 `PATH` 最前面。

## 两个容易踩的坑

**启动器不签证书。** 它只管拉服务，不管 `certs/`。新机器第一次用，要么先双击一次 `启动墨笺.ps1`（会签证书），要么手动 `node scripts/gen-cert.mjs`。缺证书时 Vite 会退回 HTTP，而网关是按 TLS 透传设计的，HTTPS 就进不去了。

**工程根目录靠位置推导。** 启动器从 `__dirname` 往上一层当工程根，也可以用环境变量 `MOJIAN_DIR` 覆盖。把 `launcher/` 单独拷走是跑不起来的，必须整个工程一起。

## 相关页面

- 源码跑起来的完整流程 → [[快速开始|Getting-Started]]
- 桌面版数据存在哪 → [[数据与安全|Data-and-Security]]
