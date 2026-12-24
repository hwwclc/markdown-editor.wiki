# 快速开始

## 环境要求

| 项目 | 要求 |
| --- | --- |
| Node.js | 20.19+ 或 22.12+（开发验证用的是 Node 22） |
| 操作系统 | Windows 10/11 最省事；macOS / Linux 可用，但少了 `.ps1` 启动脚本 |
| 浏览器 | Chrome / Edge / Firefox 等现代浏览器 |
| 磁盘 | 源码 + 依赖约 1.2 GB（`node_modules` 占大头） |

## 方式一：从源码跑（推荐给要改代码的人）

```bash
git clone https://github.com/hwwclc/markdown-editor.git
cd markdown-editor
npm install
```

不装 Git 也行：在仓库页面点绿色 `Code` → `Download ZIP`，解压后在该目录执行 `npm install`。

装完依赖，Windows 上双击 **`启动墨笺.ps1`** 即可，它会依次：

1. 调 `scripts/gen-cert.mjs` 检查并签发局域网自签证书（写入 `certs/`）
2. 后台起内部 Vite HTTPS 服务（`127.0.0.1:27840`）
3. 后台起对外网关（`:27841`，监听所有网卡）
4. 打开 `https://localhost:27841/`

脚本参数：

- `启动墨笺.ps1 -Silent` —— 只起服务，不自动开浏览器
- `启动墨笺.ps1 -Lan` —— 直接打开局域网地址而不是 localhost

想手动起也可以，开两个终端：

```bash
npm run dev          # 终端 1：内部服务，127.0.0.1:27840
node scripts/gateway.mjs   # 终端 2：对外网关，:27841
```

> 只跑 `npm run dev` 也能用，但只能访问 `https://127.0.0.1:27840/`，而且 HMR 会因为找不到 27841 而连不上。日常用还是把网关一起起起来。

## 方式二：用现成安装包

到仓库的 [Releases](https://github.com/hwwclc/markdown-editor/releases/latest) 页面下载：

| 文件 | 说明 |
| --- | --- |
| `Mojian-Setup-0.1.1.exe` | 安装版，80 MB，向导安装，自带桌面与开始菜单快捷方式 |
| `Mojian-Portable-0.1.1.exe` | 便携版，80 MB，免安装单文件，双击即用 |

装完双击图标即可，不必再开终端。安装包未做代码签名，Windows 可能提示「未知发布者」，选「更多信息 → 仍要运行」。

## 首次启动会发生什么

第一次访问任意接口时，后端会自动初始化 `data/`：

| 生成的文件 | 内容 | 后续处理 |
| --- | --- | --- |
| `data/管理员初始密码.txt` | 用户名 `admin` + 随机 16 位密码 | 登录后立刻改密码，然后删掉这个文件 |
| `data/注册口令.txt` | 随机 12 位注册口令 | 在后台改成自己想要的，然后删掉 |
| `data/users.json` | 管理员账户（密码为 scrypt 加盐哈希） | 不要提交到任何仓库 |
| `data/settings.json` | 注册口令、邀请码列表 | 同上 |

想跳过随机口令、自己指定初始注册口令，可以在**首次启动前**设置环境变量：

```powershell
$env:MOJIAN_REGISTER_PASSCODE = "你的口令"
.\启动墨笺.ps1
```

设置了环境变量就不会生成 `data/注册口令.txt`，口令直接进 `settings.json`。

## 校验是否起来了

三个信号，任意一个正常就说明服务在跑：

```powershell
# 1) 端口在监听
Get-NetTCPConnection -LocalPort 27841 -State Listen

# 2) 公开接口探活返回 {"ok":true}
curl.exe -k https://localhost:27841/api/auth/ping

# 3) 浏览器打开首页能看到登录界面
```

`curl` 里的 `-k` 是因为用了自签证书，跳过校验即可，不影响本地使用。

## 下一步

- 想搞清楚界面怎么用 → [[使用指南|User-Guide]]
- 想给家人朋友开账号 → [[账户与配额|Accounts-and-Quota]]
- 想让手机也能打开 → [[局域网与多设备|LAN-Access]]
