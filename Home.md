# 墨笺 Wiki

墨笺是一个**本地优先**的 Markdown 写作工具：左边写、右边看，多账户彼此隔离，单篇文档还能生成只读公开链接。它不需要云端，服务跑在你自己的电脑上，数据也留在那台电脑的 `data/` 目录里。

## 三分钟上手

```bash
git clone https://github.com/hwwclc/markdown-editor.git
cd markdown-editor
npm install
```

Windows 上双击 `启动墨笺.ps1`，然后浏览器打开 <https://localhost:27841/>。首次启动会生成两个文件，里面分别是管理员密码和注册口令：

- `data/管理员初始密码.txt`
- `data/注册口令.txt`

登录后先改掉这两个，再把两个 txt 删掉。

## 页面索引

| 页面 | 适合谁 | 内容 |
| --- | --- | --- |
| [[快速开始|Getting-Started]] | 第一次部署 | 环境要求、两种安装方式、首次启动校验 |
| [[使用指南|User-Guide]] | 日常写作 | 界面、模式切换、快捷键、大纲、导出 |
| [[账户与配额|Accounts-and-Quota]] | 管理员 | 注册口令、一次性邀请码、1 GiB 配额、账户管理 |
| [[分享与二维码|Sharing]] | 对外发文档 | 只读链接、二维码、收回、风险边界 |
| [[局域网与多设备|LAN-Access]] | 手机 / 平板 / 另一台电脑 | 端口分工、防火墙、证书、多设备共用 |
| [[桌面版与打包|Desktop-Build]] | 想装成 exe | Electron 打包、启动器、便携 Node |
| [[架构说明|Architecture]] | 想改代码 | 技术栈、请求链路、模块职责 |
| [[数据与安全|Data-and-Security]] | 关心数据 | data 文件构成、备份迁移、安全边界 |
| [[常见问题|FAQ]] | 卡住了 | 端口占用、证书警告、启动器打不开等 |

## 一句话理解它的形态

- **浏览器版**：`https://localhost:27841/`
- **局域网版**：`https://<本机IP>:27841/`，同一 Wi-Fi 的其他设备直接用
- **桌面版**：Electron 打包的 `墨笺.exe`（安装版 / 便携版），外加一个独立的服务启动器

三种形态共用同一套后端和同一份 `data/`，区别只在「谁在跑服务、谁在显示界面」。

## 仓库

- 源码：<https://github.com/hwwclc/markdown-editor>
- 问题反馈：<https://github.com/hwwclc/markdown-editor/issues>

> 这个 Wiki 讲的是**怎么用**；README 讲的是**项目本身长什么样**。两边的命令和端口口径是一致的。
