---
title: MathCAT への PR 124 本で CodeRabbit の指摘 87 件を数えたら、自分が変えた行への指摘は 33 件だった
tags:
  - CodeRabbit
  - ClaudeCode
  - コードレビュー
  - アクセシビリティ
  - OSS
private: true
updated_at: '2026-12-21T07:23:58+09:00'
id: 45e0216016c65aa412fa
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

数式をスクリーンリーダーで読み上げる OSS「[MathCAT](https://github.com/daisy/MathCAT)」に、2026 年 8 月から日本語の読み上げ規則の PR を出しています。規則は YAML で、変更は Claude Code に書かせています。

upstream に出す前には、毎回自分の fork で Draft PR を作り、CodeRabbit にレビューを頼んでいます（以下、この fork でのレビューを「下見」と呼びます）。upstream で merge された私の PR は、12 月までに 128 本になりました。下見で受けた指摘が実際にどれだけ役に立ったのか、一度数えてみることにしました。

## 下見の流れ

1 本の PR ごとに、次の順で進めています。

1. Claude Code が規則を直し、テストと読み上げ（Open JTalk）で確かめる
2. fork（`yasumorishima/MathCAT`）に Draft PR を作り、`@coderabbitai review` とコメントする
3. 指摘を 1 件ずつ、英語の原典の規則・実際の読み上げ・テストで確かめ、採るか決める
4. upstream の main からブランチを切り直して daisy/MathCAT に PR を出し、fork の Draft PR は閉じる

Draft PR は自動ではレビューされないので、2 のコメントで毎回頼んでいます。upstream の PR には CodeRabbit は付いていません（2026-12-21 に私の PR の #720・#1365、まだ open の #1367 を見て、CodeRabbit のコメントは 0 件でした）。CodeRabbit が私の変更を見るのは、下見のときだけです。

## 数え方

fork の PR 124 本（2026-08-10〜12-20）について、CodeRabbit が残したコメントを GitHub の API で全部取りました。124 本のうち 121 本が日本語の規則の PR で、残りの 3 本は Rust のテストなど日本語以外の小さな修正です。

```bash
# PR ごとに 3 か所を取る（会話・レビュー本文・行への指摘）
gh api --paginate "repos/yasumorishima/MathCAT/issues/$n/comments"
gh api --paginate "repos/yasumorishima/MathCAT/pulls/$n/reviews"
gh api --paginate "repos/yasumorishima/MathCAT/pulls/$n/comments"
```

PR ごとの結果は、bot の文面で分類しました（「Actionable comments posted: 0」なら指摘なし、「Draft PR not reviewed」ならレビューが走っていない、など）。行への指摘 87 件は、1 件ずつ次の 2 点を判定しました。

- 指摘された行が、自分が変えた行か（対応する upstream の PR の差分と照らす）
- 自分が変えた行なら、最後の upstream の PR に指摘どおりの直しが入っているか

判定は Claude（Opus）のサブエージェントに GitHub の履歴を読ませて行い、この記事で挙げる例は私も差分を開いて確かめました。

## 124 本のうち 118 本でレビューが走った

![下見の PR 124 本のうち 118 本でレビューが走った](https://raw.githubusercontent.com/yasumorishima/zenn-content/master/images/coderabbit-mathcat-1.png)

走らなかった 6 本は、Draft のままレビューを頼んでいなかったものが 4 本と、回数の上限に当たったものが 2 本です。ただ、1 本の PR に何回か commit を足したとき、最後の commit までレビューが届いたかは、この数字には入っていません。「レビューが走った」は、その PR で 1 回以上走ったという意味です。

行への指摘があった PR は 33 本、細かい指摘（Nitpick）だけの PR が 1 本、指摘なしが 84 本でした。

## 指摘 87 件のうち、自分が変えた行への指摘は 33 件

![指摘 87 件のうち、自分が変えた行への指摘は 33 件](https://raw.githubusercontent.com/yasumorishima/zenn-content/master/images/coderabbit-mathcat-2.png)

いちばん意外だったのはここです。指摘の 6 割は、私が触っていない行についてのものでした。

fork の main を upstream に合わせないまま Draft PR を作ると、その間に upstream に入った他の人の変更まで差分に含まれます。CodeRabbit はそれも「この PR の変更」として読みます。54 件の内訳は、中国語の規則 14・Rust のソース（`src/`）11・ハンガリー語 8・スペイン語 8・CI の設定 4 などでした。日本語のファイルへの指摘でも 3 件は、他の人が入れた行が対象でした。

月ごとに見ると、8〜9 月の指摘 10 件はすべて自分が変えた行への指摘で、他の人の変更への指摘は 54 件とも 11〜12 月に出ていました。下見の PR は 8〜9 月が 20 本、10 月が 1 本、11 月が 78 本、12 月が 25 本で、数が一気に増えた時期と重なります。

## 自分が変えた行への指摘 33 件のうち、採ったのは 18 件

![自分が変えた行への指摘 33 件：採ったのは 18 件](https://raw.githubusercontent.com/yasumorishima/zenn-content/master/images/coderabbit-mathcat-3.png)

CodeRabbit は指摘ごとに重要度（Major／Minor など）を付けます。Minor は 29 件中 17 件、Major は 4 件中 1 件を採りました。

採らなかった 15 件は、中身で 3 つに分かれます。

- 確かめた上で残したもの：7 件
- 指摘そのものが誤っていたもの：4 件
- 返事をせず、規則も変えていないもの：4 件

### 採った例：微分の規則で 6 件

微分・偏微分・積分の読み上げを足した PR（upstream #1183）では、6 件の指摘を全部採ってから出しました。たとえば「階数の比較が文字列で行われているので、n² と n₂ が同じ階数とみなされる」という指摘です。XPath の `=` はノードの文字列で比べるので、どちらも `n2` になります。最終版では要素の名前（`local-name()`）も比べる形に直しています。ほかにも、`d/dx + y` の `+` を落として微分と読んでしまう、階数が 2³ のときに 23 階と読む、といった、テストに書いていなかった形を拾ってくれました。

### 採った例：直しの直しまで拾われた

角の大きさを読む規則で、「角 x の大きさ」が「角 角 x の大きさ」になる、という指摘を受けて直しました。すると次のレビューで、「角の名前を読まない指定（silent）の角では、今度は『角』がどこにも出ず『x の大きさ』になる」と指摘されました。両方を直したものが upstream #969 です。1 回目の直しを Claude Code が書き、それを CodeRabbit が見直す、という往復が 1 本の PR の中で起きていました。

### 採らなかった例：確かめた上で残した

「≡ と ≅ がどちらも『合同』と読まれ、恒等式が合同に聞こえる」という Major の指摘です。読みが同じなのは事実です。ただ、日本の学校の幾何では ≡ は合同の記号で、NVDA の日本語の記号の読みも「合同」です。恒等式として書かれた式は、別の規則で「恒等的にイコール」と読みます。そこで、そのままにして、理由を PR の本文に書きました（upstream #988）。

### 採らなかった例：指摘が誤っていた

「読み上げの区切りの計算から、0 の前のカンマが消えるはずなので、テストの期待値を直すべき」という Major の指摘がありました。CodeRabbit が区切りの規則を手で追った結果でしたが、実際にテストを回すとカンマは残り、全言語のテストが通りました。

もう 1 つは、座標の読みの「点終了」を「終点」に直すべき、という指摘です。英語の原典ではここは「end point」で、座標の読みの終わりを示す印です（分数の「分数終了」と同じ役目）。線分の端の点という意味ではないので、採りませんでした。

ナビゲーションの「右に読み上げできません」を不自然とした指摘には、英語の原典が「cannot read right」という能力の否定であること、同じファイルの他の行も同じ形であることを返信しました。CodeRabbit からは「その説明が正しい」と返ってきています。

## まとめ

今回の数字では、下見の 124 本のうち 118 本でレビューが走り、87 件の指摘が出ました。そのうち自分が変えた行への指摘は 33 件で、採ったのは 18 件です。

個人的に大きかったのは 2 つです。1 つは、テストに書いていない入力の形（n² と n₂、2³、silent の角）を拾ってくれたこと。もう 1 つは、指摘の 6 割が古い main から混ざった他の人の変更への指摘だったことです。1 件ずつ「自分が変えた行か」を確かめてはいましたが、割合で見たのは今回が初めてでした。

採らなかった指摘にも、読みが同じという事実の指摘のように、判断の理由を PR に書き残すきっかけになったものがありました。どの指摘も、英語の原典・実際の読み上げ・テストのどれかで確かめてから決めています。

## 付録

- 分類に使った bot の文面

| 分類 | 文面 |
|---|---|
| 指摘あり | 行への指摘がある、または `Actionable comments posted: 1` 以上 |
| 細かい指摘だけ | `Nitpick comments (1)` 以上 |
| 指摘なし | `No actionable comments` / `Actionable comments posted: 0` |
| Draft で走らず | `Draft PR not reviewed` |
| 回数の上限 | `rate limit` / `Review limit reached` |

- 判定の結果（87 件）：自分が変えた行 33・他の人の変更 54。33 件の内訳は、採った 18（Major 1・Minor 17）、採らなかった 15（Major 3・Minor 12）。指摘の内容が正しかったか：正しい 25・誤り 4・判断できない 4
