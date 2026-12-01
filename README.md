# Poker Cash Game Settlement

德州扑克现金局结算工具，无需安装，[点击即可使用](https://lonely701.github.io/poker-settlement/)。

A settlement tool for Texas Hold’em cash games. No installation required. [Launch the tool](https://lonely701.github.io/poker-settlement/) in your browser.

输入玩家人数、代号、买入次数（含首次买入）、单次买入筹码（默认 110）、筹码价值及结束筹码。工具自动核对筹码、计算个人盈亏，并生成玩家之间的转账清单。

Enter the number of players, player aliases, buy-ins (including the initial buy-in), buy-in size (110 chips by default), chip value and final stacks. The tool automatically checks chip counts, calculates individual profits and losses, and generates a list of payments between players.

所有牌局数据均在浏览器本地处理和保存，不上传至服务器。也可[下载 HTML 文件](./index.html)离线使用。

All session data is processed and stored locally in your browser. You can also [download the HTML file](./index.html) for offline use.

<img src="assets/screenshot.png" width="50%">

## 手牌排名 Hand Rankings

标准 52 张牌德州扑克（长牌），从强到弱：

Standard 52-card Texas Hold’em (full deck), ranked from strongest to weakest:

| 排名 Rank | 牌型 | Hand | 示例 Example |
|---|---|---|---|
| 1 | 皇家同花顺 | Royal Flush | A♠ K♠ Q♠ J♠ 10♠ |
| 2 | 同花顺 | Straight Flush | 9♠ 8♠ 7♠ 6♠ 5♠ |
| 3 | 四条 | Four of a Kind | A♠ A♥ A♦ A♣ K♠ |
| 4 | 葫芦 | Full House | K♠ K♥ K♦ Q♠ Q♥ |
| 5 | 同花 | Flush | A♠ J♠ 8♠ 5♠ 2♠ |
| 6 | 顺子 | Straight | 9♠ 8♥ 7♦ 6♣ 5♠ |
| 7 | 三条 | Three of a Kind | Q♠ Q♥ Q♦ 9♣ 5♠ |
| 8 | 两对 | Two Pair | J♠ J♥ 8♦ 8♣ A♠ |
| 9 | 一对 | One Pair | 10♠ 10♥ A♦ 8♣ 5♠ |
| 10 | 高牌 | High Card | A♠ J♥ 8♦ 5♣ 2♠ |

从 7 张可用牌中选出最强的 5 张。A 可用于 A-K-Q-J-10 或 5-4-3-2-A 顺子；花色不分大小，最佳五张完全等值时平分底池。皇家同花顺是最大的同花顺。

The best five-card hand is formed from the seven available cards. An ace can be high (A-K-Q-J-10) or low (5-4-3-2-A) in a straight. All suits are equal in rank. If the best five-card hands are tied, the pot is split. A royal flush is the highest possible straight flush.

Play well, run good. 
