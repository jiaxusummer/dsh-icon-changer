# dsh-icon-changer

DeepSeek Harness 桌面版的**应用图标**切换插件：默认图标 / 自己的图片，随时还原。

入口：**设置 → 应用图标**。

- 改 exe 的图标资源 + `resources\tray.ico` + `resources\icon.png`
- 选图后在卡片里拖动 / 缩放，手动决定方框里的那一块
- 自动保留历史图标，可一键换回历史头像
- 需要退出 DSH 一次；后台趁关着改，改完自动重开
- 每次改前备份、改后逐张比对，对不上自动还原
- 只支持 Windows 桌面版

## DSH 兼容

支持 DSH `0.2.2-rc.1` 至 `0.3.0-rc.x`（`engines.dsh: >=0.2.2-rc.1 <0.4.0-0`）。

- 0.3.0 起宿主客户端改用 React 19，设置壳拆出 `ui-settings-general`；本插件注册的 `settings.section`、`slots` 以及 `@deepseek-ai/dsh-client-ui-settings` 注入名都不变。
- 0.3.0-rc.2 上已加载为 active（`dsh.compatibility.dshReleases` 已列入 `0.3.0-rc.2: compatible`）；只支持 Windows 桌面版。

## 安装

从 npm 装：

```sh
dsh plugin --profile desktop add dsh-icon-changer
```

也可以从 GitHub 装：

```sh
dsh plugin --profile desktop add https://github.com/jiaxusummer/dsh-icon-changer
```

本地开发直接把本目录当 bundle 装：

```sh
dsh plugin --profile desktop add link:C:\path\to\dsh-icon-changer
```

装完重启 DSH，在 **设置 → 应用图标** 里用。

## 发布

npm 包名 `dsh-icon-changer`。发新版时改 `package.json` 的 `version`：

```sh
pnpm publish
```

`license`、`files`、`exports` 已经齐了，不用每次补。

## 文档

完整说明（原理、踩坑、应急）见 [docs/DETAIL.md](docs/DETAIL.md)；字体/字号、卡片布局、按钮状态的规则见 [docs/LAYOUT.md](docs/LAYOUT.md)。作者本机的 `_规范\插件规范.md` 不随插件发布。

默认图标来自 DeepSeek Harness 官方安装包，仅用于还原官方外观；插件图标是另画的。MIT License。
