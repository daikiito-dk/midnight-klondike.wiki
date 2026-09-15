<html><head></head><body><h1>Midnight Klondike Wiki</h1><blockquote><p><strong>深夜のカード室で、静かに一組。</strong></p></blockquote><p>Midnight Klondike は、ブラウザですぐに遊べるクラシックな **Klondike Solitaire（クロンダイク・ソリティア）**です。</p><p>ビルド環境や外部依存を必要とせず、1枚のHTMLファイルで動作します。</p><h2>ゲームの目的</h2><p>52枚のカードをすべて4つの <strong>Foundation（組札）</strong> に移動させればクリアです。</p><p>Foundation はスートごとに、</p><p><strong>A → 2 → 3 → … → Q → K</strong></p><p>の順番で積み上げます。</p><h2>ゲーム画面</h2><p>ゲームには主に4つのエリアがあります。</p><ul><li><p><strong>Tableau</strong> — 7列の場札</p></li><li><p><strong>Stock</strong> — 山札</p></li><li><p><strong>Waste</strong> — 山札から引いたカード</p></li><li><p><strong>Foundation</strong> — 最終的にカードを集める4つの組札</p></li></ul><h3>Tableau</h3><p>Tableauではカードを、</p><p><strong>数字の大きい順 + 赤黒交互</strong></p><p>に並べます。</p><p>例：</p><pre><code class="language-text">8♠
7♥
6♣
5♦
</code></pre><p>複数枚つながったカード列は、そのまままとめて移動できます。</p><p>空いた列には <strong>K（キング）</strong> を置くことができます。</p><h2>Draw 1 / Draw 3</h2><p>Midnight Klondike では2種類のゲームモードを選択できます。</p><h3>Draw 1</h3><p>山札から1枚ずつカードを引きます。</p><p>比較的自由にカードを確認できるため、初心者にも向いています。</p><h3>Draw 3</h3><p>山札から3枚ずつカードを引きます。</p><p>Wasteのカード順を意識する必要があり、Draw 1よりも計画性が重要になります。</p><h2>操作方法</h2>
操作 | 動作
-- | --
クリック | 最適な移動先へカードを移動
ダブルクリック | Foundationへ移動
ドラッグ | カードまたはカード列を移動
N | 新しいゲーム
U | Undo
H | Hint
Space / D | 山札からカードを引く
A | Auto-Finish
M | サウンドON/OFF

<h2>クリア条件</h2><p>すべてのカードをFoundationへ移動するとゲームクリアです。</p><p>クリア時にはカードが跳ねるようなフィニッシュ演出が表示されます。</p><h2>Hint</h2><p>Hint機能は、単に「動かせるカード」をランダムに提示するのではなく、ゲームを前進させる可能性の高い手を探します。</p><p>基本的には、</p><ol><li><p>Foundationへ送れるカード</p></li><li><p>裏向きカードをめくれる手</p></li></ol><p>などが優先されます。</p><p>ただし、Hintは必ずしも唯一の最善手を意味するものではありません。</p><h2>Auto-Finish</h2><p>すべてのカードが表向きになった後は、Auto-Finishを利用できます。</p><p>終盤のカードを1枚ずつ操作する代わりに、Foundationへの移動を自動化できます。</p><h2>Stats</h2><p>ゲーム終了後の記録として、以下の統計情報を確認できます。</p><ul><li><p>Win Rate</p></li><li><p>Best Score</p></li><li><p>Fastest Time</p></li><li><p>Fewest Moves</p></li><li><p>Current Streak</p></li><li><p>Best Streak</p></li><li><p>Draw 1 Win Rate</p></li><li><p>Draw 3 Win Rate</p></li><li><p>直近12ゲームの結果</p></li></ul><p>記録は使用しているブラウザのローカルストレージに保存されます。</p><h2>このゲームの特徴</h2><p>Midnight Klondike は、昔ながらのソリティアを「深夜のカード室」のような雰囲気で楽しめることを目指しています。</p><p>カードには紙や活版印刷を意識したビジュアルを採用し、サウンドも外部音源ではなくブラウザ上で生成しています。</p><p>ゲームそのものはシンプルですが、</p><p><strong>「あと1手で裏返せるカードをどう作るか」</strong></p><p><strong>「空いた列をいつ作るか」</strong></p><p><strong>「Foundationへ送るタイミングは今なのか」</strong></p><p>といった判断が、ゲームの奥深さにつながっています。</p><h2>Wiki</h2><ul><li><p><a href="https://chatgpt.com/c/%E9%81%8A%E3%81%B3%E6%96%B9">遊び方</a></p></li><li><p><a href="https://chatgpt.com/c/%E3%83%AB%E3%83%BC%E3%83%AB">ルール</a></p></li><li><p><a href="https://chatgpt.com/c/%E6%93%8D%E4%BD%9C%E6%96%B9%E6%B3%95">操作方法</a></p></li><li><p><a href="https://chatgpt.com/c/%E3%82%B9%E3%82%B3%E3%82%A2%E3%83%AA%E3%83%B3%E3%82%B0">スコアリング</a></p></li><li><p><a href="https://chatgpt.com/c/%E6%94%BB%E7%95%A5%E3%82%AC%E3%82%A4%E3%83%89">攻略ガイド</a></p></li><li><p><a href="https://chatgpt.com/c/Draw-1-%E6%94%BB%E7%95%A5">Draw 1 攻略</a></p></li><li><p><a href="https://chatgpt.com/c/Draw-3-%E6%94%BB%E7%95%A5">Draw 3 攻略</a></p></li><li><p><a href="https://chatgpt.com/c/%E4%B8%8A%E7%B4%9A%E8%80%85%E5%90%91%E3%81%91%E6%88%A6%E7%95%A5">上級者向け戦略</a></p></li><li><p><a href="https://chatgpt.com/c/Hint%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6">Hintについて</a></p></li><li><p><a href="https://chatgpt.com/c/Auto-Finish%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6">Auto-Finishについて</a></p></li><li><p><a href="https://chatgpt.com/c/Stats%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6">Statsについて</a></p></li></ul></body></html># Midnight Klondike Wiki

> **深夜のカード室で、静かに一組。**

Midnight Klondike は、ブラウザですぐに遊べるクラシックな **Klondike Solitaire（クロンダイク・ソリティア）**です。

ビルド環境や外部依存を必要とせず、1枚のHTMLファイルで動作します。

## ゲームの目的

52枚のカードをすべて4つの **Foundation（組札）** に移動させればクリアです。

Foundation はスートごとに、

**A → 2 → 3 → … → Q → K**

の順番で積み上げます。

## ゲーム画面

ゲームには主に4つのエリアがあります。

* **Tableau** — 7列の場札
* **Stock** — 山札
* **Waste** — 山札から引いたカード
* **Foundation** — 最終的にカードを集める4つの組札

### Tableau

Tableauではカードを、

**数字の大きい順 + 赤黒交互**

に並べます。

例：

```text
8♠
7♥
6♣
5♦
```

複数枚つながったカード列は、そのまままとめて移動できます。

空いた列には **K（キング）** を置くことができます。

## Draw 1 / Draw 3

Midnight Klondike では2種類のゲームモードを選択できます。

### Draw 1

山札から1枚ずつカードを引きます。

比較的自由にカードを確認できるため、初心者にも向いています。

### Draw 3

山札から3枚ずつカードを引きます。

Wasteのカード順を意識する必要があり、Draw 1よりも計画性が重要になります。

## 操作方法

| 操作            | 動作            |
| ------------- | ------------- |
| クリック          | 最適な移動先へカードを移動 |
| ダブルクリック       | Foundationへ移動 |
| ドラッグ          | カードまたはカード列を移動 |
| `N`           | 新しいゲーム        |
| `U`           | Undo          |
| `H`           | Hint          |
| `Space` / `D` | 山札からカードを引く    |
| `A`           | Auto-Finish   |
| `M`           | サウンドON/OFF    |

## クリア条件

すべてのカードをFoundationへ移動するとゲームクリアです。

クリア時にはカードが跳ねるようなフィニッシュ演出が表示されます。

## Hint

Hint機能は、単に「動かせるカード」をランダムに提示するのではなく、ゲームを前進させる可能性の高い手を探します。

基本的には、

1. Foundationへ送れるカード
2. 裏向きカードをめくれる手

などが優先されます。

ただし、Hintは必ずしも唯一の最善手を意味するものではありません。

## Auto-Finish

すべてのカードが表向きになった後は、Auto-Finishを利用できます。

終盤のカードを1枚ずつ操作する代わりに、Foundationへの移動を自動化できます。

## Stats

ゲーム終了後の記録として、以下の統計情報を確認できます。

* Win Rate
* Best Score
* Fastest Time
* Fewest Moves
* Current Streak
* Best Streak
* Draw 1 Win Rate
* Draw 3 Win Rate
* 直近12ゲームの結果

記録は使用しているブラウザのローカルストレージに保存されます。

## このゲームの特徴

Midnight Klondike は、昔ながらのソリティアを「深夜のカード室」のような雰囲気で楽しめることを目指しています。

カードには紙や活版印刷を意識したビジュアルを採用し、サウンドも外部音源ではなくブラウザ上で生成しています。

ゲームそのものはシンプルですが、

**「あと1手で裏返せるカードをどう作るか」**

**「空いた列をいつ作るか」**

**「Foundationへ送るタイミングは今なのか」**

といった判断が、ゲームの奥深さにつながっています。

## Wiki

* [[遊び方](https://chatgpt.com/c/%E9%81%8A%E3%81%B3%E6%96%B9)](遊び方)
* [[ルール](https://chatgpt.com/c/%E3%83%AB%E3%83%BC%E3%83%AB)](ルール)
* [[操作方法](https://chatgpt.com/c/%E6%93%8D%E4%BD%9C%E6%96%B9%E6%B3%95)](操作方法)
* [[スコアリング](https://chatgpt.com/c/%E3%82%B9%E3%82%B3%E3%82%A2%E3%83%AA%E3%83%B3%E3%82%B0)](スコアリング)
* [[攻略ガイド](https://chatgpt.com/c/%E6%94%BB%E7%95%A5%E3%82%AC%E3%82%A4%E3%83%89)](攻略ガイド)
* [[Draw 1 攻略](https://chatgpt.com/c/Draw-1-%E6%94%BB%E7%95%A5)](Draw-1-攻略)
* [[Draw 3 攻略](https://chatgpt.com/c/Draw-3-%E6%94%BB%E7%95%A5)](Draw-3-攻略)
* [[上級者向け戦略](https://chatgpt.com/c/%E4%B8%8A%E7%B4%9A%E8%80%85%E5%90%91%E3%81%91%E6%88%A6%E7%95%A5)](上級者向け戦略)
* [[Hintについて](https://chatgpt.com/c/Hint%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)](Hintについて)
* [[Auto-Finishについて](https://chatgpt.com/c/Auto-Finish%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)](Auto-Finishについて)
* [[Statsについて](https://chatgpt.com/c/Stats%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)](Statsについて)