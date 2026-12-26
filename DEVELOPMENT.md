# 锦绣新春 · 开发维护说明

这个文件给维护者看，不打进插件包。用户安装与设置见 [README.md](README.md)。

## 基本情况

- 类型：视觉主题
- 当前版本：1.4.1
- 接口版本：api 1.7
- GitHub 仓库：https://github.com/Meng-Yu-Li/nexttodo-splendid-new-year
- 最新发布包：`..\_发布包\锦绣新春-1.4.1.zip`
- 主题简介：宫灯纳福，牡丹、双鲤团花与金线织锦。

## 目录说明

- `plugin.json`：主题定义、配色、主题选项、截图与字体。
- `images/`、`icons/`、`fonts/`、`sounds/`：背景图、图标、字体与音效素材。
- `screenshots/`：市场宣传图 `promo-palace.jpg`，展示浅色与深色外观。
- `README.md` / `README.en.md`：中英文用户说明。

## 构建与发布

没有 `package.json`，使用官方 CLI 构建和检查：

```sh
npx @nexttodo/plugin@1.7.0 build
npx @nexttodo/plugin@1.7.0 check dist/plugin.zip --strict
```

更新 `plugin.json` 的 `version` 后提交，打 `vX.Y.Z` 标签推送，由工作流构建 Release。

## 注意事项

- 春节主题图片元素多，发布前复审截图：只展示真实功能，不出现不合适文字或内容。
- 修改配色后重跑 `check --strict`，并检查字体与素材版权合规。
