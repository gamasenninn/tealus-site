---
marp: true
theme: tealus
paginate: true
header: 'Tealus — 使い方の続き'
footer: '2026 / OSS / MIT License'
---

<!--
Pitch: 使い方の続き（応用編） / 基本編を終えた人向け
正典: docs.tealus.dev/guide/advanced/ の「応用機能」
狙い: 必要なものから拾う。1 機能 = どのボタンをどう押すか + 実画面 + まとめ。4 章 15 枚。
姉妹: 基本の使い方 (/pitch/usage/)。小野さん依頼 (2026-12-16, ドキュメント検証ルーム)。Fable と共同でアウトライン設計。
実スクショ (docs/images/screens) + Aivis 音声ナレーション。無い画面は文字のみ (画面を創作しない)。
-->

<!-- _class: cover -->

# Tealus

## 使い方の続き（応用編）

### 基本の 6 ステップの、その先へ

---

## これから覚える、4 つのまとまり

基本編を終えた人向け。順番どおりでなく、**必要なものから拾って**大丈夫。

<figure style="margin:0">
<svg viewBox="-2 0 1004 150" role="img" aria-label="4つのまとまり: 伝える→さばく→声でつながる→AIに頼む" style="width:100%;height:auto;font-family:'Inter','Noto Sans JP',sans-serif">
  <defs>
    <marker id="rr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="#00796B"/>
    </marker>
  </defs>
  <rect x="0" y="30" width="220" height="90" rx="14" fill="#E6F7F5" stroke="#00B4A0" stroke-width="2"/>
  <circle cx="110" cy="60" r="18" fill="#00B4A0"/><text x="110" y="67" text-anchor="middle" fill="#FFFFFF" font-size="19" font-weight="800">A</text>
  <text x="110" y="104" text-anchor="middle" fill="#00796B" font-size="22" font-weight="700">伝える</text>
  <line x1="224" y1="75" x2="246" y2="75" stroke="#00796B" stroke-width="2.5" marker-end="url(#rr)"/>
  <rect x="250" y="30" width="220" height="90" rx="14" fill="#E6F7F5" stroke="#00B4A0" stroke-width="2"/>
  <circle cx="360" cy="60" r="18" fill="#00B4A0"/><text x="360" y="67" text-anchor="middle" fill="#FFFFFF" font-size="19" font-weight="800">B</text>
  <text x="360" y="104" text-anchor="middle" fill="#00796B" font-size="22" font-weight="700">さばく</text>
  <line x1="474" y1="75" x2="496" y2="75" stroke="#00796B" stroke-width="2.5" marker-end="url(#rr)"/>
  <rect x="500" y="30" width="220" height="90" rx="14" fill="#E6F7F5" stroke="#00B4A0" stroke-width="2"/>
  <circle cx="610" cy="60" r="18" fill="#00B4A0"/><text x="610" y="67" text-anchor="middle" fill="#FFFFFF" font-size="19" font-weight="800">C</text>
  <text x="610" y="104" text-anchor="middle" fill="#00796B" font-size="22" font-weight="700">声でつながる</text>
  <line x1="724" y1="75" x2="746" y2="75" stroke="#00796B" stroke-width="2.5" marker-end="url(#rr)"/>
  <rect x="750" y="30" width="220" height="90" rx="14" fill="#E6F7F5" stroke="#00B4A0" stroke-width="2"/>
  <circle cx="860" cy="60" r="18" fill="#00B4A0"/><text x="860" y="67" text-anchor="middle" fill="#FFFFFF" font-size="19" font-weight="800">D</text>
  <text x="860" y="104" text-anchor="middle" fill="#00796B" font-size="22" font-weight="700">AI に頼む</text>
</svg>
</figure>

**基本編の最後でお見せした機能を、ここで 1 つずつ。使いながら少しずつで大丈夫。**

---

## A-1 ー 気持ちを返す（リアクション・スタンプ）

長押し（PC は右クリック）で絵文字、入力欄の **😊** でスタンプ。

<div style="display:flex;gap:40px;align-items:center;margin-top:4px">
<div style="flex:1;min-width:0">

- **リアクション**: 長押し → 上の絵文字 7 種から選ぶ。同じ絵文字をもう一度で取り消し。**✅ は「完了」の印**
- **スタンプ**: 入力欄の **😊** → 下の列でパックを選ぶ → タップで送信
- 右上の **＋** で、1 行の指示から 16 枚のパックを作れます（1 日 3 つまで・全社に公開）

</div>
<div style="flex:0 0 auto;display:flex;gap:14px;align-items:center">
<img src="img/reaction-bubbles.png" alt="吹き出し下のリアクション（🙏 と 👍 2）" style="max-width:170px;max-height:300px;width:auto;height:auto;border-radius:14px;box-shadow:0 8px 28px rgba(22,33,46,.16);border:1px solid #DCE6E4">
<img src="img/stamp-picker.png" alt="スタンプを選ぶ画面（下の列でパック切り替え、右上の ＋ で作成）" style="max-width:170px;max-height:300px;width:auto;height:auto;border-radius:14px;box-shadow:0 8px 28px rgba(22,33,46,.16);border:1px solid #DCE6E4">
</div>
</div>

**ひと言返さなくても、気持ちはすぐ返せます。**

---

## A-2 ー @ で名指しする（メンション）

入力欄で **@** → 候補から選ぶ → `@名前` が入る → 送信。

<div style="display:flex;gap:44px;align-items:center;margin-top:4px">
<div style="flex:1;min-width:0">

- `@名前` は**色付き**で表示されます
- **`@all` / `@here` はありません**。書いても普通の文字で、全員には飛びません
- 通知は普段のメッセージと同じ扱い（メンションだけ優先する仕組みはありません）

</div>
<img src="img/ai-reply.png" alt="先頭の @ が色付きで出る例（ここではアシスタント宛て）" style="flex:0 0 auto;max-width:330px;max-height:250px;width:auto;height:auto;border-radius:14px;box-shadow:0 8px 28px rgba(22,33,46,.16);border:1px solid #DCE6E4">
</div>

**誰に読んでほしいかを、はっきり示せます。**

---

## B-1 ー 探す（検索）

トーク一覧の上、またはトーク画面ヘッダーの **虫めがね** から。

<div style="display:flex;gap:44px;align-items:center;margin-top:4px">
<div style="flex:1;min-width:0">

- キーワードを入れる → 結果をタップで**その発言へジャンプ**
- 参加中の**全部屋が対象**。音声の**文字起こしも探せます**
- **📋 TODO** や **# タグ** のチップで絞り込み（下タブに検索はありません）

</div>
<img src="img/search-results.png" alt="全ルーム検索の結果（📋 TODO チップ、本文のキーワードがハイライト）" style="flex:0 0 auto;max-width:300px;max-height:320px;width:auto;height:auto;border-radius:14px;box-shadow:0 8px 28px rgba(22,33,46,.16);border:1px solid #DCE6E4">
</div>

**「あれ、どこで言ったっけ」を、すぐ見つけられます。**

---

## B-2 ー あとでやる印（TODO）

メッセージを**長押し** →「**TODO**」。基本編の長押しメニューの続きです。

<div style="display:flex;gap:44px;align-items:center;margin-top:4px">
<div style="flex:1;min-width:0">

- TODO タグに**チェック**（新しいタグも作れます）
- 一覧は検索画面の **📋 TODO** チップから
- チェックで完了（取り消し線）、**★** で優先度

</div>
<img src="img/todo-add.png" alt="長押し →「TODO」で出る小さな画面（TODO タグのチェックと新規作成欄）" style="flex:0 0 auto;max-width:340px;max-height:215px;width:auto;height:auto;border-radius:14px;box-shadow:0 8px 28px rgba(22,33,46,.16);border:1px solid #DCE6E4">
</div>

**流したくない 1 本に、印をつけておけます。**

---

## B-3 ー やることを一覧で持つ（タスク一覧）

トーク一覧の上の**タスクのアイコン**から（赤い数字は期限切れの件数）。

<div style="display:flex;gap:40px;align-items:center;margin-top:4px">
<div style="flex:1;min-width:0">

- 区分は「**決める / 手を動かす / 待ち / 今日でなくてよい**」（ほかに保留）
- □ で済み、「**直す**」で題・期限・区分、下の「**足す**」で手入力、「**印刷**」も
- TODO は投稿 1 件の印、タスクは**まとめた 1 件**。アシスタントに頼むと足せます（済みにするのは本人）

</div>
<div style="flex:0 0 auto;display:flex;flex-direction:column;gap:10px;align-items:center">
<img src="img/tasks-icon.png" alt="トーク一覧の上のタスクのアイコン（赤い数字は期限切れ件数）" style="max-width:235px;max-height:78px;width:auto;height:auto;border-radius:12px;box-shadow:0 6px 20px rgba(22,33,46,.14);border:1px solid #DCE6E4">
<img src="img/tasks-list-crop.png" alt="タスク一覧（区分ごとの行・期限切れ/今日まで・直す）" style="max-width:225px;max-height:248px;width:auto;height:auto;border-radius:12px;box-shadow:0 8px 28px rgba(22,33,46,.16);border:1px solid #DCE6E4">
</div>
</div>

**アシスタントに頼めば、会話に散らばった「やること」を一枚にまとめられます。**

---

## C-1 ー 通話する

トーク画面ヘッダーの**受話器**から。

<div style="display:flex;gap:44px;align-items:center;margin-top:4px">
<div style="flex:1;min-width:0">

- 「音声 ON/OFF」「映像 ON/OFF」を選んで「**開始**」（両方 OFF は不可）
- 受ける側は**緑の受話器**で応答
- グループは**途中参加・退出**ができます（家庭の回線なら同時 4〜6 人が目安）

</div>
<img src="img/call-confirm.png" alt="「通話を開始しますか？」の画面（音声 ON・映像 ON とキャンセル・開始）" style="flex:0 0 auto;max-width:330px;max-height:235px;width:auto;height:auto;border-radius:14px;box-shadow:0 8px 28px rgba(22,33,46,.16);border:1px solid #DCE6E4">
</div>

**その場で声が必要なときは、チャットから通話へ。**

---

## C-2 ー トランシーバー

ヘッダーの**電波アイコン**で接続（橙色が接続中、もう一度で切断）。仕組みが動く環境で・通話中でないときに出ます。

<div style="display:flex;gap:40px;align-items:center;margin-top:4px">
<div style="flex:1;min-width:0">

- つないだら、いつもの入力欄の**マイク**を押す →「🔴 リアルタイム送信中」。声は**つないでいる人に**届きます
- 専用ボタンはありません（基本編の音声と同じ操作）
- 「**送信**」でチャットにも残り、「**キャンセル**」なら残りません（聞いていた人にはもう届いています）

</div>
<div style="flex:0 0 auto;display:flex;flex-direction:column;gap:12px;align-items:center">
<img src="img/transceiver-header.png" alt="ヘッダーの電波アイコンが橙色（接続中）" style="max-width:300px;max-height:60px;width:auto;height:auto;border-radius:12px;box-shadow:0 6px 20px rgba(22,33,46,.14);border:1px solid #DCE6E4">
<img src="img/transceiver-recording.png" alt="録音画面に「リアルタイム送信中」（キャンセル・送信）" style="max-width:250px;max-height:235px;width:auto;height:auto;border-radius:12px;box-shadow:0 8px 28px rgba(22,33,46,.16);border:1px solid #DCE6E4">
</div>
</div>

**つないでいる人どうしなら、話した声がその場で届きます。**

---

## D-1 ー AI を呼ぶ（@アシスタント・🤖）

先頭に **@アシスタント** を付けて送るか、入力欄の **🤖** を押す。

<div style="display:flex;gap:44px;align-items:center;margin-top:4px">
<div style="flex:1;min-width:0">

- 🤖 を押すと、**正しい宛先が先頭に入ります**（はじめはパネルが出ず、宛先だけが入ります）
- 付け忘れたら、その投稿を**編集して先頭に足せば**起きます（自分の投稿・一度きり）
- 「**最近の指示**」から前の指示を再利用できます（**☆** で固定）

</div>
<img src="img/agent-panel.png" alt="🤖 を押して出る「エージェントに聞く」パネル（宛先と最近の指示・☆ で固定）" style="flex:0 0 auto;max-width:245px;max-height:325px;width:auto;height:auto;border-radius:14px;box-shadow:0 8px 28px rgba(22,33,46,.16);border:1px solid #DCE6E4">
</div>

**メンションの付け忘れで空振り、を減らせます。**

---

## D-2 ー AI の答えを声で聞く（読み上げ）

下タブ「**設定**」→「**AI回答の読み上げ**」を ON（既定は OFF・この端末だけ）。

<div style="display:flex;gap:44px;align-items:center;margin-top:4px">
<div style="flex:1;min-width:0">

- AI の返事が届くと、**その端末のスピーカーで読み上げ**ます
- 吹き出しの **🔈** を押せば、その発言を**最後まで**読みます
- 自動読み上げは長い返事だと途中まで（声は部屋の設定によります）

</div>
<img src="img/settings-tts.png" alt="設定画面の「AI回答の読み上げ」の切り替え" style="flex:0 0 auto;max-width:330px;max-height:215px;width:auto;height:auto;border-radius:14px;box-shadow:0 8px 28px rgba(22,33,46,.16);border:1px solid #DCE6E4">
</div>

**画面を見られないときも、AI の答えを耳で受け取れます。**

---

## D-3 ー AI と声で話す（会話モード）

**部屋の管理者が開けた部屋だけ**、ヘッダーにマイクのアイコンが出ます。

<div style="display:flex;gap:40px;align-items:center;margin-top:4px">
<div style="flex:1;min-width:0">

- マイク → 専用画面 →「**押しながら話す**」を押している間だけ届き、離すと AI が答えます
- **AI が**話している途中に押せば**割り込め**ます。残したい答えだけ「**このルームに残す**」
- **話した音声は OpenAI に送られます**。会話は部屋に残りません（文字起こしはサーバーに 7 日間）。決まりがある部屋では使う前に確認を

</div>
<div style="flex:0 0 auto;display:flex;flex-direction:column;gap:10px;align-items:center">
<img src="img/voicechat-header.png" alt="ヘッダーに増えた「AI と話す」のマイクのアイコン" style="max-width:280px;max-height:56px;width:auto;height:auto;border-radius:12px;box-shadow:0 6px 20px rgba(22,33,46,.14);border:1px solid #DCE6E4">
<img src="img/voicechat-crop.png" alt="会話モードの画面（押しながら話す・このルームに残す）" style="max-width:172px;max-height:255px;width:auto;height:auto;border-radius:12px;box-shadow:0 8px 28px rgba(22,33,46,.16);border:1px solid #DCE6E4">
</div>
</div>

**押して話すと、すぐ声で返事が来ます。**

---

## ほかにも、こんなことが

場面が来たら使うもの。詳しい手順は[ドキュメント](https://docs.tealus.dev/guide/)の「応用機能」へ。

<div style="display:flex;gap:40px;align-items:center;margin-top:4px">
<div style="flex:1;min-width:0">

- **フォーム**: 選んで「**回答する**」を押すだけ（ボタンの字は違うことも／一度答えると締まります）
- **お知らせ**: ホーム画面の「**お知らせ**」タブで、全社の連絡を読めます
- **マルチトーク（PC）**: トーク一覧の上のボタンから、複数の部屋を 1 画面に並べます
- **@cc-名**: PC で待つ AI を呼ぶ書き方。**1 行目の先頭に、飾らずに**書きます

</div>
<img src="img/form-bubble.png" alt="回答フォームのカード（選択肢と回答ボタン）" style="flex:0 0 auto;max-width:215px;max-height:215px;width:auto;height:auto;border-radius:14px;box-shadow:0 8px 28px rgba(22,33,46,.16);border:1px solid #DCE6E4">
</div>

**使う場面が来たら、ここから docs をたどってください。**

---

## ボタンが出ない・返事が来ないときは

基本編の「困っても、だいじょうぶ」の、応用版です。

- **会話モードのマイクが無い** → 開けていない部屋か、トランシーバー・通話中です
- **電波（トランシーバー）が無い** → 仕組みが動く環境で・通話中でないときに出ます
- **AI の返事が来ない** →「順番待ち」「届きませんでした」の知らせを確認（止めた部屋も）
- **@cc- が起きない** → 1 行目の先頭に、飾らずに（起きなくても送り手は気づけません）
- **ゲストの方** → スタンプ作成・タスク一覧・お知らせ・AI の応答は使えません

**出ないのには理由があります。分からなければ、部屋の管理者に聞いてください。**

---

<!-- _class: cta -->

## 気になったものから、ひとつ

- **詳しい手順（画面つき）**: [docs.tealus.dev/guide/](https://docs.tealus.dev/guide/) の「応用機能」
- 基本をおさらいするなら: [基本の使い方（6 ステップ）](https://tealus.dev/pitch/usage/)

**全部を覚えなくて大丈夫。使う場面が来たら、ひとつずつ。**
