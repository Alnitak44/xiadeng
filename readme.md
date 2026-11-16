# 虾蹬公益图床 · Picora 插件

![插件图标](assets/icon.svg)

为 [Picora](https://github.com/Alnitak44/Picora) 添加 [虾蹬图床](https://ai01.teleapi.top/img/)（`ai01.teleapi.top/img/`，公益图床）支持。站点要求用 **Linux DO 账号登录**才能上传，插件通过登录后的会话 Cookie 上传图片。

> 非官方插件，与虾蹬图床站点及其运营者无隶属关系。公益服务不承诺可用性，重要图片请自行留底。

> 兼容性：Picora `1.0.8` 及以上，插件协议 `http-v2`，MIT 许可。

## 为什么需要「复制 Cookie」

该站点的上传接口只认浏览器登录会话：`POST /img/api/upload` 不带有效 Cookie 会返回 `401 先用 Linux DO 登录一下再传。`

登录走 Linux DO 的 OAuth 授权（`/img/auth/login` → `connect.linux.do/oauth2/authorize` → 回调 `/img/auth/callback`），必须在真实浏览器里完成，最后由站点下发 `imghost_session` Cookie。Picora 原生插件是声明式 HTTP 请求，不能打开浏览器、也接不住 OAuth 回调，所以：

> **在浏览器里登录一次，把会话 Cookie 填进 Picora，之后约 30 天直接上传。**

## 安装

1. 在 Picora「插件中心 → 模块仓库」安装「虾蹬公益图床」；
2. 或下载 Release 里的 `xiadeng-<版本>.picora-plugin.zip`，在「安装插件」中导入；
3. 打开「仓库 → 添加配置」，选择「虾蹬公益图床」，填写登录 Cookie。

## 获取登录 Cookie

1. 用电脑浏览器（Chrome / Edge）打开 <https://ai01.teleapi.top/img/>；
2. 点「用 Linux DO 登录」完成授权，看到「已用 Linux DO 登录：@你的ID」；
3. `F12` → **Application / 应用** → **Cookies** → `https://ai01.teleapi.top`；
4. 找到 `imghost_session`，复制它的 **Value**；
5. 在 Picora 里填成 `imghost_session=刚才复制的值`（**要带 `imghost_session=` 前缀**）。

也可以在 **Network / 网络** 面板任选一条对 `ai01.teleapi.top` 的请求，复制请求头 `Cookie:` 后面的整段内容直接粘贴。

手机端不方便开开发者工具：先在电脑上登录复制（Cookie 与设备无关），或使用带开发者工具的 Kiwi Browser。Cookie 有效期约 30 天，不必每次上传都重新获取。

## 配置项

| 配置项 | 说明 |
| --- | --- |
| 登录 Cookie | 形如 `imghost_session=xxxxxxxx`；只填值会提示未登录，粘贴时不要带换行或多余空格 |

## 上传说明

- 请求：`POST https://ai01.teleapi.top/img/api/upload`，multipart，文件字段 `file`
- 判定：HTTP 200 且响应含 `items[0].url`；失败时取响应里的 `error` 文案
- 链接：直接使用站点返回的直链
- 配额：登录用户 100 张/时、500 张/天
- 大小：网页端会把超过 10 MB 的图片先压缩，插件按原图上传，建议单张控制在 10 MB 内

## 常见问题

| 现象 | 处理 |
| --- | --- |
| 未登录或登录已过期 | Cookie 填错或过期；确认带了 `imghost_session=` 前缀 |
| 上传成功但「我传过的」看不到 | 站点把记录存在浏览器 localStorage，插件上传不写这条记录，属正常现象 |
| 429 / 超出配额 | 等下一个小时，或换账号 |
| 413 / 图片过大 | 压缩到 10 MB 以内 |
| 404 | 站点接口路径变更，检查插件是否有新版本 |
| 链接打不开 | 站点可能下架了违规图或触发风控，与插件无关 |
| 想删图 | 该站不提供自助删除（页面写明「要删图找站长」），插件无云端删除能力 |

失败详情见「设置 → 诊断日志」，日志不会记录 Cookie 原文。

## 权限与安全

- 网络权限只允许 `ai01.teleapi.top`，Cookie 只会发往该站点
- 仅读取用户主动选择的上传文件，不枚举本地文件、不执行脚本
- 登录 Cookie 等同于账号登录态：只填在 Picora 本地配置，不要分享；不再使用时可在站点点「退出」使其失效

## 开发

```text
.
├── plugin.json       插件元信息
├── uploader.json     程序入口：配置字段、权限、上传请求
├── readme.md         本文档（同时打进插件包）
├── LICENSE
├── assets/icon.svg   图标
├── tools/pack.ps1    打包脚本
└── docs/开发说明.md   接口实测记录、设计取舍与发布流程
```

打包：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\pack.ps1 -Force
```

输出 `releases/xiadeng-<版本>.picora-plugin.zip` 并打印 SHA256。插件协议见 [Picora 插件开发文档](https://github.com/Alnitak44/Picora/blob/main/docs/PLUGINS.md)。

## 许可

本仓库代码以 MIT 许可发布，详见 [LICENSE](LICENSE)。站点内容与服务由虾蹬图床运营者提供，不在本仓库许可范围内。
