# 金铲铲之战 · Skydive 中文 Skill

**从第一张牌学起，再谈怎么保前四、争第一。** 适用于国服 PC 版的截图、回放、局面推演和复盘。

[从零学一局](zh-CN/first-game/SKILL.md)　·　[12 篇基础教程](zh-CN/INDEX.md)　·　[实战打法](SKILL.md)　·　[赛季资料](SEASON.md)

> “我已经买了一个远程英雄，怎么还是少一个人？”
>
> 先在备战席找它。图里上阵人数是 5/6，已经有空位。把它拖到己方后排，看到 6/6 就行，金币可以先留着。

![准备阶段读图练习，先补上空位，再决定是否要花钱。](zh-CN/hud/assets/board.svg)

## 第一次用

1. 把**整个仓库**放在电脑上。已有 Git 工作目录就直接用它。首次下载也可以在 GitHub 选择 **Code → Download ZIP**，解压后保留原目录结构，特别是 `zh-CN` 文件夹。
2. 找到和 `README.md` 同一层的 [SKILL.md](SKILL.md)，在 Windows 右键选择“复制文件地址”或“复制为路径”。将下面的 `【文件地址】` 替换为该文件的完整路径。
3. 在 ChatGPT 桌面端的 **设置 → 集成 → Skydive → 自定义指令 → 编辑** 中追加以下内容并保存。[查看 Skydive 官方说明](https://learn.chatgpt.com/docs/features/skydive)

```text
我说“金铲铲”“调用金铲铲”或“测试金铲铲”时，请用记事本读完【文件地址】，再按里面的说明处理我的问题。读不到就告诉我哪个文件没打开，不要猜。其他对话照常。
```

原来的入口路径没变就不用重新填。短口令依靠自定义指令，单独打开 GitHub 页面不会自动安装。实际读取速度和覆盖层显示取决于桌面环境。

## 不开游戏也能试

| 在 Skydive 输入 | 看什么结果 |
| --- | --- |
| **测试金铲铲** | 只回两个短词，对照根目录 `SKILL.md` 和 `SEASON.md` 的最后一行，顺序一致即可。 |
| **金铲铲，基础自测** | 用三行回答[读图练习](zh-CN/hud/SKILL.md)、[升星计算](zh-CN/stars-traits/SKILL.md)和[漏球案例](zh-CN/carousel-loot/SKILL.md)。能借此检查子目录有没有读到。 |
| **金铲铲，从零学一局** | 用一个例子说清怎样买牌、派人、自动战斗、看结算，以及什么时候才算进前四。 |

想试临场判断，可以问“我有八张主 C，外面两家同行，还追不追？” 它应该结合对手实际拿了几张、自己还能扛几轮、有没有可用复制器来判断。缺少信息就说明不确定。

## 哪些内容会随赛季变？

| 文件 | 放什么 | 什么时候改 |
| --- | --- | --- |
| [基础教程](zh-CN/INDEX.md) | 胜负、回合、界面和基本操作 | 长期保留。底层规则或界面确实改变时，先说明差异，确认后再修订 |
| [入口与实战规则](SKILL.md) | 口令、每轮优先级、运营、转型和追三星 | 局后列出失误及建议，玩家确认后再改 |
| [赛季资料](SEASON.md) | 当前版本的英雄、装备、强化数值、特殊模式与出处 | 遇到变化再核对。可以单独更新本地这一份，写不进去就列出建议 |

本地编辑不会自动提交到 GitHub。更新工作目录之前，先查看有没有自己留的赛季笔记，保留未提交的改动。

## 名称与资料

仓库名里的 **FFGS** 来自 [Riot Games 对《金铲铲之战》的英文称呼 Fight for the Golden Spatula](https://www.riotgames.com/en/work-with-us/job/6197738/senior-game-product-manager-monetization-and-growth-ffgs-shanghai-china)。玩家常说的 **TFT** 指[《云顶之弈》Teamfight Tactics](https://teamfighttactics.leagueoflegends.com/en-gb/news/game-updates/what-is-teamfight-tactics/)。查资料时请分清两款游戏。内部标识 `jcc` 沿用中文拼音缩写，方便已有的本地口令继续使用。

玩法主线参考[腾讯发布的游戏介绍](https://www.taptap.cn/app/176937?os=pc)与[国服 PC 公告](https://www.taptap.cn/moment/877554340288528895)。各篇另列渠道新手教程、转载说明或玩家资料。示意图和算例只用于教学，模式和版本差异以游戏内实际说明为准。

本项目是个人整理的实验版，目录参考 [xfey/skydive-skills](https://github.com/xfey/skydive-skills/tree/main/skills/games/balatro)。[总目录](INDEX.md)供人查阅，[app.json](app.json)记录分组，每篇放在 `zh-CN/主题/SKILL.md`。请遵守[游戏社区公约](https://www.riotgames.com/zh-cn/community-pact)，请勿用于联网自动代打。
