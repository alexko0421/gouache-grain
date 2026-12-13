# 颗粒水粉 gouache-grain

一个 Claude Code skill。它让 agent 每次都按同一套步骤画插画：水粉笔触，油画棒式的碎边，整张图铺一层胶片颗粒，重复的物件带镜头模糊。配色固定为奶油纸，加一个冷色和一个暖色。

| 满 Full | 枱面 Spread | 中 Mid | 疏 Sparse |
|---|---|---|---|
| ![](references/samples/full-dim-sum-steamers.jpg) | ![](references/samples/spread-guangzhou-table.jpg) | ![](references/samples/mid-runners-promenade.jpg) | ![](references/samples/sparse-lemon-tea.jpg) |

## 安装

```bash
git clone https://github.com/alexko0421/gouache-grain ~/.claude/skills/gouache-grain
```

装好后，在 Claude Code 里说「用颗粒水粉画一张……」，或者直接输入 `/gouache-grain`。

## 出图需要什么

第 7 步通过 [Codex CLI](https://github.com/openai/codex) 生成图片，需要登录 ChatGPT 账号：

```bash
npm i -g @openai/codex
```

```bash
codex login
```

如果你用别的生图工具，把第 6 步填好的英文 prompt 交给它就行。其余步骤都不依赖具体工具。

## 它怎么工作

1. 先按用途选构图：同一样东西铺满整张（满）、一张桌上摆满不同的东西（枱面）、一个主角加背景模糊（中）、几样小物件配大片留白（疏）。
2. 从限定色板里选一个冷色和一个暖色。物件本身的颜色不在色板里时，也要画进色板。「枱面」例外：碗碟和桌面用色板，食物保留本身的颜色。
3. 套用固定的 prompt 模板，然后出图。
4. 用 8 条检查清单逐张检查，不合格就只加强不合格的那一句，再出一次，最多 3 轮。

每条规则都写了原因，很多是真正出图测试后才补上的，比如「不准出现天空和地平线」「人脸只画几笔」。

## 灵感来源

三组参考：小红书「未烬野」收藏的埃塞俄比亚水粉插画，意大利工作室 Cromia Design 为 Villa Nadar 酒店做的品牌视觉，小红书「Lumiue」的油画棒插画。原图版权归原作者，所以这个 repo 不附带原图。
