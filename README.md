# 锦绣新春 · Splendid New Year

> NextTodo 极繁新春贺岁主题插件 · v1.1.0

把 NextTodo 搬进一座灯火通明的新春宅院：页眉是朱红灯笼、红梅、牡丹、鎏金折扇与祥云簇拥的泥金花框，两侧是金桔、鞭炮、锦鲤、牡丹与雕梁画栋，远处是暖雾里的青山与亭台。浅色是晨光里的泥金宣纸，深色是爆竹烟花点亮的朱漆夜色——把中国人过年最讲究的那份热闹、吉庆与富贵气，全部装进待办清单。

## 亮点

- **双套明暗**：
  - 浅色「朱砂泥金」：象牙米纸底配深栗墨文字、朱砂红主色与香槟金点缀；页眉是工笔重彩的灯笼梅花花框，四周环绕金桔、牡丹、折扇、元宝与祥云，底部有金鳞狮头与远山亭台；
  - 深色「灯火元夕」：深枣红与墨黑夜色，页眉是发光的红灯笼与烟花，底部是金色牡丹、元宝、折扇与点点星火；深酒红卡片配鎏金圆角方框，选中态是一抹朱砂红。
- **双套新春配色**：在外观 → 主题选项 → 节日配色里切换：
  - **朱砂鎏金**：朱砂红 + 香槟金 + 深栗墨，最经典的中国年；
  - **青瓷鎏金**：青瓷玉绿 + 淡金，像初春新茶与青瓷盏（背景插画仍是同一座新春宅院，界面强调色转为青绿）。
- **新春手绘线性图标**：23 个圆润节日图标，包括红灯笼（接下来）、梅花日历、铜钱文件夹、中国结（插件）、八芒齿轮（设置）、五角星（开始）、铜铃提醒、沙漏、菱形吊牌等；插件图标是深朱红圆角底、双层金环、一盏泛光的红灯笼、金色五角星与流苏，并点缀金色祥云。
- **鎏金团扇空态**：空状态是一枚圆形鎏金灯笼徽章（透明圆形蒙版）——浅色是泥金圆框内的大红灯笼、红梅、牡丹、折扇、金元宝与红包，深色是烟花与暖光环绕的发光灯笼，像一枚悬在页面上的节日漆盘。
- **贺岁质感**：卡片 20px / 控件 14px / 弹窗 28px 圆角；内嵌暖金阴影；玻璃回弹控件与轻快弹跳（112%）；朱砂色圆角方形勾选框像印章；标题用毛笔楷书、字重 600、字距 4；完成任务触发 `burst` 动效与深枣红底、鎏金字的「撤销」提示条。
- **锣鼓爆竹音效**：完成、解锁、清空三段原创合成音效——小堂鼓、小锣、清脆鞭炮与金铃，古筝式五声音阶琶音，以及收束的大锣与钟琴和弦，WAV 格式。
- **14 个新春宝石色文件夹**：朱砂红、琥珀橙、古金、明黄、松枝绿、孔雀青、冰湖蓝、紫罗兰、牡丹粉、胡桃棕……像一排喜庆的彩纸标签。

## 预览

| 手机浅色 | 手机深色 | 手机详情 |
| --- | --- | --- |
| `screenshots/phone-light.png` | `screenshots/phone-dark.png` | `screenshots/phone-detail.png` |

| 电脑浅色 | 外观与节日配色 |
| --- | --- |
| `screenshots/desktop-light.png` | `screenshots/appearance.png` |

## 安装

1. 下载发布包 `NextTodo-锦绣新春主题-1.1.0.zip`（也可在 GitHub Releases 下载）。
2. 打开 NextTodo →「我」→「插件」→「添加插件」→「从文件安装」，选择这个 zip。
3. 前往「我」→「外观」→ 点选「锦绣新春」。
4. 在「主题选项 → 节日配色」里选择「朱砂鎏金」或「青瓷鎏金」；在「明暗」里选择跟随系统 / 浅色 / 深色。

电脑端可在「账号和设置」里找到插件与外观。

## 开发

```bash
npm install
npm run build        # 生成 dist/plugin.zip
npm run check -- --strict
```

主题为纯清单插件（`plugin.json` + 图片 / 字体 / 图标 / 音效），无需页面脚本。目录结构：

- `plugin.json`：主题清单、配色、样式与素材引用
- `images/`：新春宅院背景、页眉花框与鎏金团扇空态插画（WebP）
- `fonts/`：马善政毛笔楷书与站酷小薇体 WOFF2 及两份 OFL 授权文本
- `icons/`：23 个主题图标 SVG 与插件图标 `icon.svg`
- `sounds/`：`done.wav`、`unlock.wav`、`clear.wav`
- `screenshots/`：真机验证截图（390×844 手机、1280×860 电脑）
- `.github/workflows/release.yml`：推送 `v*` 标签后自动构建并创建 GitHub Release

发布前请在 GitHub 仓库打与 `plugin.json` 版本一致的标签（例如 `v1.1.0`），标签说明会作为更新日志展示。

## 素材与字体授权

- **插画**：本主题中的新春宅院背景、灯火夜景背景、页眉花框与鎏金团扇空态插画为 AI 生成后经本地处理（等比缩放、分段淡出、圆形透明蒙版）制作，可随本插件一并使用与分发。
- **图标与音效**：SVG 图标与 WAV 音效均为本项目原创生成（音效为 Python 合成）。
- **字体**：本主题使用两款 SIL Open Font License 1.1 授权的开源中文字体，可免费用于个人及商业用途（包括嵌入本主题并随插件分发），不得单独出售字体本身。两款字体均由官方 TTF 转换为 WOFF2 以便加载，未修改字形：
  - **标题**：马善政毛笔楷书（Ma Shan Zheng），Copyright 2018 The Ma Shan Zheng Project Authors（https://github.com/googlefonts/mashanzheng）
  - **正文**：站酷小薇体（ZCOOL XiaoWei），Copyright 2018 The ZCOOL XiaoWei Project Authors（https://github.com/googlefonts/zcool-xiaowei）

  **Ma Shan Zheng 授权原文**（位于 `fonts/OFL-MaShanZheng.txt`）：

```text
Copyright 2018 The Ma Shan Zheng Project Authors (https://github.com/googlefonts/mashanzheng)

This Font Software is licensed under the SIL Open Font License, Version 1.1.
This license is copied below, and is also available with a FAQ at:
http://scripts.sil.org/OFL


-----------------------------------------------------------
SIL OPEN FONT LICENSE Version 1.1 - 26 February 2007
-----------------------------------------------------------

PREAMBLE
The goals of the Open Font License (OFL) are to stimulate worldwide
development of collaborative font projects, to support the font creation
efforts of academic and linguistic communities, and to provide a free and
open framework in which fonts may be shared and improved in partnership
with others.

The OFL allows the licensed fonts to be used, studied, modified and
redistributed freely as long as they are not sold by themselves. The
fonts, including any derivative works, can be bundled, embedded, 
redistributed and/or sold with any software provided that any reserved
names are not used by derivative works. The fonts and derivatives,
however, cannot be released under any other type of license. The
requirement for fonts to remain under this license does not apply
to any document created using the fonts or their derivatives.

DEFINITIONS
"Font Software" refers to the set of files released by the Copyright
Holder(s) under this license and clearly marked as such. This may
include source files, build scripts and documentation.

"Reserved Font Name" refers to any names specified as such after the
copyright statement(s).

"Original Version" refers to the collection of Font Software components as
distributed by the Copyright Holder(s).

"Modified Version" refers to any derivative made by adding to, deleting,
or substituting -- in part or in whole -- any of the components of the
Original Version, by changing formats or by porting the Font Software to a
new environment.

"Author" refers to any designer, engineer, programmer, technical
writer or other person who contributed to the Font Software.

PERMISSION & CONDITIONS
Permission is hereby granted, free of charge, to any person obtaining
a copy of the Font Software, to use, study, copy, merge, embed, modify,
redistribute, and sell modified and unmodified copies of the Font
Software, subject to the following conditions:

1) Neither the Font Software nor any of its individual components,
in Original or Modified Versions, may be sold by itself.

2) Original or Modified Versions of the Font Software may be bundled,
redistributed and/or sold with any software, provided that each copy
contains the above copyright notice and this license. These can be
included either as stand-alone text files, human-readable headers or
in the appropriate machine-readable metadata fields within text or
binary files as long as those fields can be easily viewed by the user.

3) No Modified Version of the Font Software may use the Reserved Font
Name(s) unless explicit written permission is granted by the corresponding
Copyright Holder. This restriction only applies to the primary font name as
presented to the users.

4) The name(s) of the Copyright Holder(s) or the Author(s) of the Font
Software shall not be used to promote, endorse or advertise any
Modified Version, except to acknowledge the contribution(s) of the
Copyright Holder(s) and the Author(s) or with their explicit written
permission.

5) The Font Software, modified or unmodified, in part or in whole,
must be distributed entirely under this license, and must not be
distributed under any other license. The requirement for fonts to
remain under this license does not apply to any document created
using the Font Software.

TERMINATION
This license becomes null and void if any of the above conditions are
not met.

DISCLAIMER
THE FONT SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO ANY WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT
OF COPYRIGHT, PATENT, TRADEMARK, OR OTHER RIGHT. IN NO EVENT SHALL THE
COPYRIGHT HOLDER BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
INCLUDING ANY GENERAL, SPECIAL, INDIRECT, INCIDENTAL, OR CONSEQUENTIAL
DAMAGES, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF THE USE OR INABILITY TO USE THE FONT SOFTWARE OR FROM
OTHER DEALINGS IN THE FONT SOFTWARE.
```

  **ZCOOL XiaoWei 授权原文**（位于 `fonts/OFL-ZCOOLXiaoWei.txt`）：

```text
Copyright 2018 The ZCOOL XiaoWei Project Authors (https://github.com/googlefonts/zcool-xiaowei/)

This Font Software is licensed under the SIL Open Font License, Version 1.1.
This license is copied below, and is also available with a FAQ at:
http://scripts.sil.org/OFL


-----------------------------------------------------------
SIL OPEN FONT LICENSE Version 1.1 - 26 February 2007
-----------------------------------------------------------

PREAMBLE
The goals of the Open Font License (OFL) are to stimulate worldwide
development of collaborative font projects, to support the font creation
efforts of academic and linguistic communities, and to provide a free and
open framework in which fonts may be shared and improved in partnership
with others.

The OFL allows the licensed fonts to be used, studied, modified and
redistributed freely as long as they are not sold by themselves. The
fonts, including any derivative works, can be bundled, embedded, 
redistributed and/or sold with any software provided that any reserved
names are not used by derivative works. The fonts and derivatives,
however, cannot be released under any other type of license. The
requirement for fonts to remain under this license does not apply
to any document created using the fonts or their derivatives.

DEFINITIONS
"Font Software" refers to the set of files released by the Copyright
Holder(s) under this license and clearly marked as such. This may
include source files, build scripts and documentation.

"Reserved Font Name" refers to any names specified as such after the
copyright statement(s).

"Original Version" refers to the collection of Font Software components as
distributed by the Copyright Holder(s).

"Modified Version" refers to any derivative made by adding to, deleting,
or substituting -- in part or in whole -- any of the components of the
Original Version, by changing formats or by porting the Font Software to a
new environment.

"Author" refers to any designer, engineer, programmer, technical
writer or other person who contributed to the Font Software.

PERMISSION & CONDITIONS
Permission is hereby granted, free of charge, to any person obtaining
a copy of the Font Software, to use, study, copy, merge, embed, modify,
redistribute, and sell modified and unmodified copies of the Font
Software, subject to the following conditions:

1) Neither the Font Software nor any of its individual components,
in Original or Modified Versions, may be sold by itself.

2) Original or Modified Versions of the Font Software may be bundled,
redistributed and/or sold with any software, provided that each copy
contains the above copyright notice and this license. These can be
included either as stand-alone text files, human-readable headers or
in the appropriate machine-readable metadata fields within text or
binary files as long as those fields can be easily viewed by the user.

3) No Modified Version of the Font Software may use the Reserved Font
Name(s) unless explicit written permission is granted by the corresponding
Copyright Holder. This restriction only applies to the primary font name as
presented to the users.

4) The name(s) of the Copyright Holder(s) or the Author(s) of the Font
Software shall not be used to promote, endorse or advertise any
Modified Version, except to acknowledge the contribution(s) of the
Copyright Holder(s) and the Author(s) or with their explicit written
permission.

5) The Font Software, modified or unmodified, in part or in whole,
must be distributed entirely under this license, and must not be
distributed under any other license. The requirement for fonts to
remain under this license does not apply to any document created
using the Font Software.

TERMINATION
This license becomes null and void if any of the above conditions are
not met.

DISCLAIMER
THE FONT SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO ANY WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT
OF COPYRIGHT, PATENT, TRADEMARK, OR OTHER RIGHT. IN NO EVENT SHALL THE
COPYRIGHT HOLDER BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
INCLUDING ANY GENERAL, SPECIAL, INDIRECT, INCIDENTAL, OR CONSEQUENTIAL
DAMAGES, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF THE USE OR INABILITY TO USE THE FONT SOFTWARE OR FROM
OTHER DEALINGS IN THE FONT SOFTWARE.
```

## License

主题清单、图标与音效代码采用 MIT License（见 `LICENSE`）；字体部分遵循上方 SIL OFL 1.1。
