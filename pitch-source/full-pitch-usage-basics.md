---
marp: true
theme: tealus
paginate: true
header: 'Tealus — 基本の使い方'
footer: '2026 / OSS / MIT License'
---

<!--
Pitch: 使い方（基本） / 新規ユーザー向けオンボーディング
正典: docs.tealus.dev/guide/ の「基本操作」(setup / login / chat / group / media / voice)
狙い: 実際の画面を触りながら迷わない・段階的に学べる。6 ステップ。
小野さん依頼 (2026-12-16, ドキュメント検証ルーム f3e66f11)。音声ナレーションは未付与 (別途)。
-->

<!-- _class: cover -->

# Tealus

## 基本の使い方

### はじめての人が、迷わず使い始めるための 6 ステップ

---

## まずは、この 6 つだけ

<figure style="margin:0">
<svg viewBox="0 0 1180 150" role="img" aria-label="6ステップ: 入れる→入る→話す→作る→送る→声" style="width:100%;height:auto;font-family:'Inter','Noto Sans JP',sans-serif">
  <defs>
    <marker id="rr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="#00796B"/>
    </marker>
  </defs>
  <rect x="0" y="30" width="160" height="90" rx="14" fill="#E6F7F5" stroke="#00B4A0" stroke-width="2"/>
  <circle cx="80" cy="60" r="18" fill="#00B4A0"/><text x="80" y="67" text-anchor="middle" fill="#FFFFFF" font-size="20" font-weight="800">1</text>
  <text x="80" y="104" text-anchor="middle" fill="#00796B" font-size="22" font-weight="700">入れる</text>
  <line x1="164" y1="75" x2="200" y2="75" stroke="#00796B" stroke-width="2.5" marker-end="url(#rr)"/>
  <rect x="204" y="30" width="160" height="90" rx="14" fill="#E6F7F5" stroke="#00B4A0" stroke-width="2"/>
  <circle cx="284" cy="60" r="18" fill="#00B4A0"/><text x="284" y="67" text-anchor="middle" fill="#FFFFFF" font-size="20" font-weight="800">2</text>
  <text x="284" y="104" text-anchor="middle" fill="#00796B" font-size="22" font-weight="700">入る</text>
  <line x1="368" y1="75" x2="404" y2="75" stroke="#00796B" stroke-width="2.5" marker-end="url(#rr)"/>
  <rect x="408" y="30" width="160" height="90" rx="14" fill="#E6F7F5" stroke="#00B4A0" stroke-width="2"/>
  <circle cx="488" cy="60" r="18" fill="#00B4A0"/><text x="488" y="67" text-anchor="middle" fill="#FFFFFF" font-size="20" font-weight="800">3</text>
  <text x="488" y="104" text-anchor="middle" fill="#00796B" font-size="22" font-weight="700">話す</text>
  <line x1="572" y1="75" x2="608" y2="75" stroke="#00796B" stroke-width="2.5" marker-end="url(#rr)"/>
  <rect x="612" y="30" width="160" height="90" rx="14" fill="#E6F7F5" stroke="#00B4A0" stroke-width="2"/>
  <circle cx="692" cy="60" r="18" fill="#00B4A0"/><text x="692" y="67" text-anchor="middle" fill="#FFFFFF" font-size="20" font-weight="800">4</text>
  <text x="692" y="104" text-anchor="middle" fill="#00796B" font-size="22" font-weight="700">作る</text>
  <line x1="776" y1="75" x2="812" y2="75" stroke="#00796B" stroke-width="2.5" marker-end="url(#rr)"/>
  <rect x="816" y="30" width="160" height="90" rx="14" fill="#E6F7F5" stroke="#00B4A0" stroke-width="2"/>
  <circle cx="896" cy="60" r="18" fill="#00B4A0"/><text x="896" y="67" text-anchor="middle" fill="#FFFFFF" font-size="20" font-weight="800">5</text>
  <text x="896" y="104" text-anchor="middle" fill="#00796B" font-size="22" font-weight="700">送る</text>
  <line x1="980" y1="75" x2="1016" y2="75" stroke="#00796B" stroke-width="2.5" marker-end="url(#rr)"/>
  <rect x="1020" y="30" width="160" height="90" rx="14" fill="#E6F7F5" stroke="#00B4A0" stroke-width="2"/>
  <circle cx="1100" cy="60" r="18" fill="#00B4A0"/><text x="1100" y="67" text-anchor="middle" fill="#FFFFFF" font-size="20" font-weight="800">6</text>
  <text x="1100" y="104" text-anchor="middle" fill="#00796B" font-size="22" font-weight="700">声</text>
</svg>
</figure>

1. **入れる** — アプリを入れる（PWA）　2. **入る** — ログイン　3. **話す** — メッセージ
4. **作る** — 相手・グループ　5. **送る** — 写真・ファイル　6. **声** — 音声メッセージ

**この 6 つを順に触れば、ひと通り使えます。応用はその先で。**

---

## STEP 1 ー アプリを入れる（PWA）

アプリストアからの入手は不要。管理者から届いた **URL をブラウザで開く**だけで使えます。「ホーム画面に追加」しておくと、ふつうのアプリのように開けます。

- **スマホ（iOS / Android）**: 共有ボタン（iOS）またはメニュー（Android）→「ホーム画面に追加」
- **PC（Chrome / Edge）**: アドレスバーの**インストールアイコン**→「インストール」

**ホーム画面に入れておくと、次からはワンタップ。あとで出てくる「共有で送る」も使えます。**

---

## STEP 2 ー ログインする

管理者から届いた**ユーザー ID** と**パスワード**を入れて「ログイン」。

- 仮パスワードのままなら、最初に新しいパスワード（**8 文字以上**）へ変更します
- ログインすると「**ホーム**」が開き、お知らせが並びます
- 画面のいちばん下のタブは **ホーム / トーク / 設定** の 3 つ。会話は「**トーク**」から

**会話はすべて、下の「トーク」タブから。まずはここを開きます。**

---

## STEP 3 ー メッセージを送る・受け取る

トーク一覧から相手やグループを開き、下の入力欄に文字を入れて送ります。

<figure style="margin:0">
<svg viewBox="0 0 1180 180" role="img" aria-label="入力欄。左に＋(写真・ファイル)とスタンプ、中央に入力欄、右は空ならマイク・文字を入れると送信▶" style="width:100%;height:auto;font-family:'Inter','Noto Sans JP',sans-serif">
  <rect x="16" y="28" width="1148" height="88" rx="44" fill="#FFFFFF" stroke="#DCE6E4" stroke-width="2"/>
  <circle cx="74" cy="72" r="28" fill="#F4F9F8" stroke="#DCE6E4" stroke-width="2"/>
  <line x1="74" y1="58" x2="74" y2="86" stroke="#00796B" stroke-width="4" stroke-linecap="round"/>
  <line x1="60" y1="72" x2="88" y2="72" stroke="#00796B" stroke-width="4" stroke-linecap="round"/>
  <text x="14" y="150" text-anchor="start" fill="#5C7079" font-size="16">写真・ファイル</text>
  <circle cx="150" cy="72" r="26" fill="#F4F9F8" stroke="#DCE6E4" stroke-width="2"/>
  <circle cx="142" cy="67" r="2.6" fill="#00796B"/><circle cx="158" cy="67" r="2.6" fill="#00796B"/>
  <path d="M140,78 Q150,86 160,78" fill="none" stroke="#00796B" stroke-width="2.6" stroke-linecap="round"/>
  <text x="205" y="150" text-anchor="start" fill="#5C7079" font-size="16">スタンプ</text>
  <rect x="196" y="50" width="800" height="44" rx="22" fill="#FFFFFF" stroke="#DCE6E4" stroke-width="1.5"/>
  <text x="220" y="79" fill="#9AA7AD" font-size="23">メッセージを入力…</text>
  <circle cx="1092" cy="72" r="32" fill="#00B4A0"/>
  <path d="M1080,56 L1080,88 L1108,72 z" fill="#FFFFFF"/>
  <text x="1078" y="150" text-anchor="middle" fill="#5C7079" font-size="16">空ならマイク / 書けば送信</text>
</svg>
</figure>

- 送信は右の **▶**、または **Ctrl+Enter**（Mac は ⌘+Enter）。**Enter は改行**です
- 届いた便はその場に出て、閉じていれば一覧に**未読の数**が付きます

**入力欄の右は「空ならマイク・書けば送信」。これだけで会話できます。**

---

## STEP 3＋ ー 返信・編集・削除（長押し）

メッセージを**長押し**（PC では右クリック）すると、できることのメニューが開きます。

- **リプライ**: その発言を引用して返信（引用をタップで元の発言へジャンプ）
- **メッセージを編集**: 自分の発言を直す（部屋の設定で許されている場合。「(編集済み)」が付きます）
- **削除**: 自分の発言を消す（相手の発言は消せません）
- ほかに **コピー / 転送 / タグ / TODO**、いちばん上の絵文字は**リアクション**

**迷ったら長押し。そのメッセージにできることが、全部そこに出ます。**

---

## STEP 4 ー 相手・グループをつくる

トーク一覧の右上の **＋（新規作成）** から始めます。

- **1 対 1 トーク**: 相手を選ぶと専用の部屋ができます（同じ相手とは重複しません）
- **グループ作成**: 名前を入れ、メンバーを選んで「作成」
- メンバーを選ばずに作ると、**自分だけのメモ**になります
- 使わない部屋は長押しで「**一覧から隠す**」（新しい便が来れば自動で戻ります）

**「＋」から、話したい相手・グループ・自分用メモまで。**

---

## STEP 5 ー 写真・ファイルを送る

入力欄の左の **＋** から、画像・動画・ファイルを選んで送ります。端末の容量は使いません（サーバー保存）。

- 送れるもの: 画像 / 動画 / PDF・Word・Excel / CSV・Markdown・JSON
- 上限: **画像 10MB・動画 1GB・その他 100MB**（超えると理由が出ます）
- 画像はタップで全画面ビューア。何枚か送ると自動でグリッドに並びます
- スマホの他のアプリの「共有」からも、Tealus の部屋へ送れます

**左の「＋」が、写真とファイルの入口です。**

---

## STEP 6 ー 声で送る（文字起こし付き）

入力欄が空のときの右の**マイク**をタップ → 録音して「送信」。

- 送った音声は**自動で文字起こし**され、吹き出しの下に文章が出ます
- 名前の聞き違いなどは、文字起こしの下の「**編集**」で直せます（原音を聴きながら）
- うまくいかなかったときは「**再文字起こし**」でやり直し（前の結果は履歴に残ります）

**声で送っても、あとから文字で読み返せる。手がふさがっていても使えます。**

---

## 困っても、だいじょうぶ

はじめてでも、失敗して困らないようになっています。

- **送れなかったとき**: 文は入力欄に残り、理由が出ます（黙って消えません）
- **つながらないとき**: 「Tealus につながっていません」で待機し、電波が戻れば自動で再接続
- **ログインの期限**: 使っていれば自動で延びます（最初のログインから 30 日で再ログイン）
- 押しても動かないように見えた操作も、今は**理由が出ます**

**失敗しても理由が出て、やり直せる。こわがらず触ってください。**

---

## 次は、応用機能へ

基本に慣れたら、こんなことも。詳しい手順は[ドキュメント](https://docs.tealus.dev/guide/)の「応用機能」に。

- 🔍 検索　・　リアクション　・　@ メンション　・　スタンプ
- ✅ タスク / TODO　・　📞 通話・トランシーバー
- 🎙 会話モード（AI と声で話す）　・　🔊 AI 回答の読み上げ
- @cc-名 で、PC で待つ AI を同じ部屋に呼ぶこともできます

**まずは 6 ステップ。その先は、使いながら少しずつで大丈夫。**

---

<!-- _class: cta -->

## はじめてみよう

- **詳しい手順（画面つき）**: [docs.tealus.dev/guide/](https://docs.tealus.dev/guide/)
- まずは「**トーク**」を開いて、ひとこと送ってみてください

**人も AI も、同じ部屋で。あなたの最初の一言から始まります。**
