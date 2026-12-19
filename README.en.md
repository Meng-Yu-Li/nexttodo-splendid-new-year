# Splendid New Year

> An opulent Lunar New Year theme plugin for NextTodo · v1.1.0

Bring NextTodo into a lantern-lit Spring Festival courtyard: the header is a gilded frame crowded with crimson lanterns, red plum blossoms, peonies, golden folding fans and auspicious clouds; kumquat branches, firecrackers, koi, peonies and painted pavilions frame the sides, with misty mountains and a pavilion in the distance. Light mode is warm gold-flecked rice paper at dawn; dark mode is a vermilion-lacquer night lit by fireworks — the fullest, most joyful and most auspicious side of Chinese New Year poured into your to-do list.

## Highlights

- **Two modes**:
  - Light "Vermilion & Gold": ivory rice-paper surfaces with dark chestnut ink, vermilion primary and champagne-gold accents; a richly painted header of lanterns and plum blossoms, surrounded by kumquats, peonies, folding fans, gold ingots and clouds, with a golden lion-dance head and distant pavilion along the bottom.
  - Dark "Lantern Night": deep date-red and lacquer-black night with glowing lanterns and fireworks in the header; golden peonies, ingots, fans and sparks below; wine-dark cards with gilded rounded-square checkboxes and a vermilion active pill.
- **Two festive palettes** (Appearance → Theme options → Festive palette):
  - **Vermilion & Gold**: vermilion red, champagne gold and chestnut ink — the classic Chinese New Year.
  - **Celadon & Gold**: celadon jade green with pale gold, like spring tea in a celadon cup (the artwork stays the same New Year courtyard; UI accents turn jade green).
- **Hand-drawn festive icons**: 23 rounded linear SVGs — a red lantern for Today, plum-blossom calendar, copper-coin folder, Chinese knot for Plugins, eight-ray gear settings, five-point star, bell reminder, hourglass, diamond tag and more. The plugin icon is a deep vermilion tile with a double gold ring, a glowing red lantern, golden star and tassels, accented with gold auspicious clouds.
- **Gilded medallion empty state**: a circular gilded lantern medallion with a transparent circular mask — in light mode an ivory-and-gold roundel holding a red lantern, plum blossoms, peonies, fan, gold ingots and red envelopes; in dark mode a glowing lantern surrounded by fireworks and warm light, like a lacquer tray floating on the page.
- **Festive finish**: card radius 20 / control 14 / dialog 28; warm inset shadows; glassy springy controls at 112%; vermilion rounded-square checkboxes like seal stamps; brush-calligraphy titles at weight 600 with 4px tracking; completing a task triggers a `burst` effect with a deep date-red, gold-lettered Undo toast.
- **Drum-and-cracker sounds**: three originally synthesized WAVs for done, unlock and clear — a small hall drum, little gong, crisp firecracker and golden chime; guzheng-style pentatonic arpeggios; and a closing big gong with glockenspiel chords.
- **14 jewel-toned folder colors**: vermilion, amber, antique gold, bright yellow, pine green, peacock teal, glacier blue, violet, peony pink, walnut brown and more.

## Screenshots

| Phone light | Phone dark | Phone detail |
| --- | --- | --- |
| `screenshots/phone-light.png` | `screenshots/phone-dark.png` | `screenshots/phone-detail.png` |

| Desktop light | Appearance & palette |
| --- | --- |
| `screenshots/desktop-light.png` | `screenshots/appearance.png` |

## Install

1. Download `NextTodo-锦绣新春主题-1.1.0.zip` (or grab it from GitHub Releases).
2. In NextTodo open **Me → Plugins → Add plugin → Install from file** and pick the zip.
3. Go to **Me → Appearance** and select **Splendid New Year**.
4. Under **Theme options → Festive palette** choose **Vermilion & Gold** or **Celadon & Gold**; under **Mode** choose System / Light / Dark.

On desktop, plugins and appearance live under **Account & settings**.

## Development

```bash
npm install
npm run build        # produces dist/plugin.zip
npm run check -- --strict
```

This is a manifest-only plugin (`plugin.json` plus images, fonts, icons and sounds) with no page scripts:

- `plugin.json` — manifest, colors, style tokens and asset references
- `images/` — New Year courtyard backgrounds, header frames and medallion empty state (WebP)
- `fonts/` — Ma Shan Zheng and ZCOOL XiaoWei WOFF2 files plus both OFL texts
- `icons/` — 23 themed SVG icons plus the plugin icon `icon.svg`
- `sounds/` — `done.wav`, `unlock.wav`, `clear.wav`
- `screenshots/` — verified captures (390×844 phone, 1280×860 desktop)
- `.github/workflows/release.yml` — pushing a `v*` tag builds and publishes a GitHub Release

Tag the repository with the same version as `plugin.json` (e.g. `v1.1.0`); the tag notes become the changelog.

## Artwork & font licensing

- **Illustrations**: the New Year courtyard and lantern-night backgrounds, header frames and medallion empty state were generated with AI and processed locally (proportional scaling, gradient fades, circular transparency masks); they may be used and redistributed with this plugin.
- **Icons & sounds**: all SVGs and WAVs are original to this project (sounds synthesized in Python).
- **Fonts**: this theme uses two open-source Chinese fonts licensed under the SIL Open Font License 1.1 — free for personal and commercial use, including embedding in this theme and redistribution with the plugin; the fonts themselves may not be sold. Both were converted from the official TTF to WOFF2 for loading without glyph modification:
  - **Titles**: Ma Shan Zheng (马善政毛笔楷书), Copyright 2018 The Ma Shan Zheng Project Authors (https://github.com/googlefonts/mashanzheng)
  - **Body**: ZCOOL XiaoWei (站酷小薇体), Copyright 2018 The ZCOOL XiaoWei Project Authors (https://github.com/googlefonts/zcool-xiaowei)

  **Ma Shan Zheng license text** (`fonts/OFL-MaShanZheng.txt`):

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

  **ZCOOL XiaoWei license text** (`fonts/OFL-ZCOOLXiaoWei.txt`):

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

The manifest, icons and sound code are MIT-licensed (see `LICENSE`); the fonts follow SIL OFL 1.1 above.
