# Poker Cash Game Settlement

德州扑克现金局结算工具，无需安装，使用浏览器[打开](https://lonely701.github.io/poker-settlement/index)即可。

输入玩家人数、代号、买入轮数（含首次买入）、每轮买入筹码（默认 110）、现金兑换比例及结束筹码。工具自动核对筹码、计算个人盈亏，并生成玩家之间的转账清单。

<img src="assets/screenshot.png" width="60%">

## 手牌排名 Hand Rankings

标准 52 张牌德州扑克（长牌），从强到弱：

| 排名 | 牌型 | Hand | 示例 |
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
