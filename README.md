# 字母小仓库 · GitHub 云端同步

手机和电脑共用 GitHub 私有仓库中的库存，无需 ChatGPT 登录或额外云数据库账号。网页地址仍为 https://liujiangnanfdg.github.io/keychain-inventory/ 。

## 首次连接

1. 在 GitHub 创建 Fine-grained personal access token。Repository access 选择 **Only select repositories**，仅选择 **liujiangnanfdg/keychain-inventory-data**。
2. Repository permissions 仅设置 **Contents: Read and write**。Metadata 的只读权限自动附带。不需要其他项目、管理、工作流或账号权限。
3. 在网页点击“连接 GitHub 云端”，自行输入令牌。请勿把令牌发到聊天或提交到仓库。
4. 在保存着最新数量的设备上，确认“使用本机当前库存建立云端”；也可以从 JSON 备份建立。其他设备连接同一库存仓库后会读取云端记录。

令牌默认只保存在当前标签页的 sessionStorage，关闭标签页后需重新连接。勾选“在这台私人设备上记住连接”后，令牌才会保存到当前浏览器 localStorage。“退出连接”会移除本设备的连接凭证；也可在 GitHub 撤销令牌。令牌到期后重新生成，云端库存不会因令牌到期而消失。

## 保存与同步

- 数据文件为私有仓库 `keychain-inventory-data` 的 `main` 分支 `inventory.json`。数据更新不触发网页仓库的 Pages 构建。
- 加减按钮只调整待确认数量；也可直接输入目标库存。卡片会显示原数量、新数量和增减幅度，点击“确认”或按回车后才提交。“取消”或 Esc 可放弃修改；离开输入框不会保存。连续加减可合并为一次提交。
- 确认保存前读取最新云端数量，使用 GitHub 文件 SHA 做并发校验；同时加减会重试合并。自动同步会保留未确认的输入；如同一字母已被其他设备修改，会提示重新输入或取消，避免覆盖新库存。
- 页面约每 30 秒检查更新，切回页面、刷新网页或点击“立即同步”也会读取云端。
- 整份导入检查云端 SHA，避免覆盖其他设备刚保存的记录。请求编号避免网络重试重复加减；保存结果不明确时暂停编辑，提示先核对。
- 未连接时继续使用本机模式。连接云端前的本机记录会单独保留，可点击“导出连接前本机记录”。导出文件不含令牌。
- 网页源代码中没有凭证。令牌只发送到 `https://api.github.com`，页面使用脚本哈希 CSP，且不加载第三方库或分析脚本。
- 本方案仍要求当前网络能够访问 GitHub Pages 和 GitHub API；不能保证所有网络或地区均可直连。离线时不能写入云端。

## 对外只读展示

- 分享链接：https://liujiangnanfdg.github.io/keychain-inventory/share.html 。这是交换清单，只展示主人选中的字母及其库存，合计也只统计展示字母。访客无需登录；页面没有库存编辑功能，也不接收任何同步令牌。
- 在管理页的“挑选用于交换的字母”中逐个勾选，点击“确认展示设置”才保存；“取消更改”可放弃。首次使用默认不展示任何字母，可全选或全部取消。该设置独立于真实库存，会保存在私有库存记录的 `publicLetters` 中，手机和电脑同步。
- 在同一个 Fine-grained token 的 **Only select repositories** 中，保留私有库存仓库，并增加专用公开仓库 **keychain-inventory-share**。仍只需 Contents 读写权限；不用授权网页源码仓库或其他项目。
- 新版管理页每次读取或确认保存云端库存后，会把已选中字母的最新数量投影到公开仓库的 `inventory.json`。公开格式 v2 只发布 `app`、`version`、包含所选字母与数量的 `items`、`revision` 和 `updatedAt`；未选中字母的数量不写入新公开文件。私有库存是唯一数据源，公开文件不会反向写入私有库存。
- 公开页每 15 秒读取一次展示数据，切回页面也会更新。GitHub 缓存、网络可能增加延迟；属于自动轮询展示，并非即时推送。各台修改库存的设备都需要刷新至新版管理页。
- 发布展示失败会单独提示，不会把已经保存的私有库存显示为保存失败；管理页后续同步时会自动重试，也可在“挑选用于交换的字母”中点击“更新展示”。无人打开新版管理页时，最后成功发布的数量仍可查看。只有看到展示更新成功，才表示公开文件已更新；访客还需要等待下一次刷新。
- 各台修改库存的设备都应刷新到本版。旧版管理页无法保留展示设置，可能使选择重置为空；新版公开格式会阻止旧版发布程序重新公开全部数量。
- 公开数据和 Git 提交历史可被任何人读取；以前已经公开的数量仍可能留在历史提交中。只读意味着没有凭证的访客不能修改云端库存；仓库主人仍可管理该公开仓库。

## 初始记录

A6 B4 C0 D1 E2 F0 G1 H0 I16 J13 K8 L0 M4 N0 O0 P6 Q7 R3 S3 T8 U0 V3 W0 X0 Y0 Z0。

合计 **85 个、15 种已拥有字母、11 种待收集字母**。初始记录不会自动覆盖已有云端库存。

## 官方接口说明

- [GitHub 专用令牌](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)
- [GitHub 文件读写接口](https://docs.github.com/en/rest/repos/contents)

网页和数据使用各自的独立仓库；其他 GitHub 项目不参与同步。
