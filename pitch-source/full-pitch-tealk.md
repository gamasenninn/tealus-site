---
marp: true
theme: tealus
paginate: true
header: 'tealk — ターミナルから Tealus'
footer: '2026 / tealk（MIT・GitHub 公開）'
---

<!-- _class: cover -->

# tealk

## ブラウザに切り替えず、ターミナルのまま Tealus で話す

### 読む・書く・新着を流す・その場で話す — ssh の箱なら、使う人の PC に何も入れずに

---

## 課題 — 作業はターミナル、会話はブラウザに取られる

サーバーを触っている最中、ログを追っている最中に、部屋のやりとりだけブラウザへ切り替えるのは地味に止まります。

- ターミナルの作業を止めて、別の画面へ行きたくない
- 相手の機械には、専用のアプリや設定を**入れたくない**（ssh はある）
- コマンドの出力を、そのまま部屋へ貼りたい
- でも、Tealus 本体には手を入れたくない

**ターミナルから出ずに、いまある Tealus でそのまま話したい。**

---

## これ 1 つ — ターミナルのまま。配り方は ssh だけ

<div style="display:flex;gap:40px;margin-top:6px">
<div style="flex:1;min-width:0">

**手元に入れて使う**
- `tealk` で話す画面。読む・書く・返信・直す・消す・リアクション
- 使う口は**ブラウザと同じ** REST と socket.io。MCP は使わない
- 本人の口座でログイン（端末でパスワードは打たない）

</div>
<div style="flex:1;min-width:0">

**ssh の箱で使う**
- 箱（docker）を 1 台建てれば、使う人の機械は `ssh` だけ
- 箱に入れるのは鍵だけ・通すのは tealk の下のコマンドだけ
- 手元に何も入れずに、同じ画面が開く

</div>
</div>

**ターミナルから出ずに話せて、配り方は「ssh だけ」でも成り立つ。**

---

## 全体の形 — 手元でも ssh 越しでも、口は同じ

<div style="text-align:center;margin-top:4px">
<svg viewBox="0 0 1180 440" role="img" aria-label="手元の tealk は REST と socket.io で Tealus 本体へ。使う人の PC は ssh だけで ssh の箱に入り、箱の中の tealk が同じ口で Tealus 本体へ。Tealus 本体はコードを変えず、部屋で人と AI が受け取る" style="width:100%;max-width:1040px;height:auto;font-family:'Noto Sans JP',sans-serif">
  <defs>
    <marker id="ar" markerWidth="9" markerHeight="9" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="#5C7079"/></marker>
  </defs>
  <!-- left inputs -->
  <rect x="24" y="66" width="208" height="66" rx="12" fill="#E6F7F5" stroke="#00796B" stroke-width="2.5"/>
  <text x="128" y="94" text-anchor="middle" fill="#00796B" font-size="15" font-weight="800">tealk（端末）</text>
  <text x="128" y="115" text-anchor="middle" fill="#5C7079" font-size="12">手元に入れて使う</text>
  <rect x="24" y="320" width="208" height="66" rx="12" fill="#F3FBFA" stroke="#00B4A0" stroke-width="2.5"/>
  <text x="128" y="348" text-anchor="middle" fill="#00796B" font-size="15" font-weight="800">使う人の PC</text>
  <text x="128" y="369" text-anchor="middle" fill="#5C7079" font-size="12">何も入れない・ssh だけ</text>
  <!-- ssh box -->
  <rect x="300" y="320" width="236" height="66" rx="12" fill="#FFFFFF" stroke="#CFD8DC" stroke-width="2"/>
  <text x="418" y="346" text-anchor="middle" fill="#2C3E44" font-size="13.5" font-weight="700">ssh の箱（docker）</text>
  <text x="418" y="367" text-anchor="middle" fill="#5C7079" font-size="11.5">ForceCommand・tealk のみ</text>
  <!-- Tealus core -->
  <rect x="604" y="160" width="226" height="88" rx="14" fill="#00B4A0" stroke="#00796B" stroke-width="2.5"/>
  <text x="717" y="194" text-anchor="middle" fill="#FFFFFF" font-size="16" font-weight="800">Tealus 本体</text>
  <text x="717" y="217" text-anchor="middle" fill="#E6F7F5" font-size="12">コードは変えない</text>
  <text x="717" y="235" text-anchor="middle" fill="#E6F7F5" font-size="11.5">REST ＋ socket.io</text>
  <!-- room -->
  <rect x="902" y="170" width="254" height="72" rx="12" fill="#E6F7F5" stroke="#00796B" stroke-width="2.5"/>
  <text x="1029" y="199" text-anchor="middle" fill="#00796B" font-size="14.5" font-weight="800">Tealus の部屋</text>
  <text x="1029" y="221" text-anchor="middle" fill="#5C7079" font-size="12">人 ＋ AI（@cc-）</text>
  <!-- arrows -->
  <line x1="232" y1="99" x2="600" y2="195" stroke="#5C7079" stroke-width="2.2" marker-end="url(#ar)"/>
  <text x="248" y="95" fill="#00796B" font-size="12.5" font-weight="700" stroke="#FFFFFF" stroke-width="3.6" stroke-linejoin="round" paint-order="stroke">読む＝REST・書く/新着＝socket.io</text>
  <line x1="232" y1="353" x2="296" y2="353" stroke="#5C7079" stroke-width="2.2" marker-end="url(#ar)"/>
  <text x="236" y="404" fill="#00796B" font-size="12.5" font-weight="700" stroke="#FFFFFF" stroke-width="3.4" stroke-linejoin="round" paint-order="stroke">ssh だけ</text>
  <line x1="536" y1="350" x2="640" y2="252" stroke="#5C7079" stroke-width="2.2" marker-end="url(#ar)"/>
  <text x="398" y="306" fill="#5C7079" font-size="11.5" stroke="#FFFFFF" stroke-width="3.4" stroke-linejoin="round" paint-order="stroke">同じ口で本体へ</text>
  <line x1="830" y1="205" x2="898" y2="205" stroke="#5C7079" stroke-width="2.2" marker-end="url(#ar)"/>
</svg>
</div>

**手元でも ssh 越しでも、Tealus から見れば同じ口。本体はそのまま。**

---

## 話す画面 — 打って Enter。番号で返信・直す・消す

<div style="background:#1E272B;border-radius:10px;padding:16px 22px;font-family:'Consolas','Noto Sans Mono',monospace;font-size:14.5px;line-height:1.7;color:#D7E0E3;text-align:left;max-width:900px;margin:8px auto">
<span style="color:#7FB3A8">── 試しの部屋（最近 20 件・/help）</span><br>
[11] 10:28 山田花子: 棚 A の棚卸し、今日中にお願いできますか<br>
[12] 10:31 自分: 見ます　<span style="color:#8a9aa0">既読 2</span><br>
[13] 10:33 山田花子: 助かります 🙏<br>
<span style="color:#00B4A0">試しの部屋&gt;</span> /r 13 午後には戻します<span style="opacity:.6">▌</span>
</div>

<div style="display:flex;gap:40px;margin-top:4px">
<div style="flex:1;min-width:0">

- `/r 12 本文`（返信）・`/e 12 本文`（自分の投稿を直す）
- `/+ 12 👍`（リアクション）・`/d 12`（消す・2 回で）
- `/ed`（エディタで書く）・`Ctrl+J`（改行）

</div>
<div style="flex:1;min-width:0">

- Tab で コマンド・部屋・`@` の名前を補う
- `@cc-班`・`@アシスタント` は、初めての宛名なら一度止めて確認
- `/help` は項目に分けて表示

</div>
</div>

**番号で指すだけ。返信も、直しも、消しも、打鍵の流れのまま。**

---

## 読む — MD で整え、添付の中まで、画像も端末で

投稿を `/v`（`/view`）で別の画面に開くと、キーで中まで読めます。

<div style="display:flex;gap:40px;margin-top:6px">
<div style="flex:1;min-width:0">

- `o`：文字の添付を中まで（`.md`・`.csv`/`.tsv`・`.json`・`.txt`、1 MB まで）
- `i`：画像を端末で（png・jpeg・gif・webp、10 MB まで）
- `h`：直された投稿の、直す前の文

</div>
<div style="flex:1;min-width:0">

- `t`：返信の元の投稿へたどる
- `c`：本文をクリップボードへ・`d`：添付のリンクを出す
- ← → で前・次の投稿へめくる

</div>
</div>

**MD は glow、画像は chafa で表示（手元では別に入れる／ssh の箱には同梱）。画像は端末が sixel を出せれば写真に近く、出せなければ色付きの文字の絵。**

---

## 探す・たどる — その場で、選ぶ画面で

<div style="display:flex;gap:40px;margin-top:6px">
<div style="flex:1;min-width:0">

- `/find 語`（`/f`）：探した結果を選ぶ画面で。打つとさらに絞り込み
- `/go 12-25`：その日の投稿へ（`/go 昨日`・`/go -3` も）
- `/unread`（`/u`）：最初の未読から古い順に

</div>
<div style="flex:1;min-width:0">

- `/links`：この画面に出た投稿の URL を一覧に
- `/n`：未読のある部屋へ
- 結果には番号が付くので、`/r 12` などがそのまま使える

</div>
</div>

**探しても、たどっても、戻ってきた番号でそのまま返信・リアクションできます。**

---

## 部屋 — 選ぶ画面・顔ぶれ・通知の止め方

<div style="display:flex;gap:40px;margin-top:6px">
<div style="flex:1;min-width:0">

- `/rooms`（`/j`）：部屋を選ぶ画面。タブ（すべて・1:1・グループ・お客様）は**ブラウザと同じ分け方**
- 文字を打つとその場で絞り込み。並びは未読 → 新しい投稿の順

</div>
<div style="flex:1;min-width:0">

- `/who`：この部屋の顔ぶれ。● はいまつないでいる人
- `/mute`・`/unmute`：この部屋の通知を自分の分だけ止める
- `/bell on/off`：自分あてと 1:1 で端末を鳴らすかどうか

</div>
</div>

**部屋の切り替えも、顔ぶれの確認も、通知の加減も、ターミナルの中で完結します。**

---

## ファイル — 一覧・取る・上げる。ssh 越しは線で運ぶ

<div style="background:#1E272B;border-radius:10px;padding:16px 22px;font-family:'Consolas','Noto Sans Mono',monospace;font-size:14px;line-height:1.7;color:#D7E0E3;text-align:left;max-width:920px;margin:8px auto">
<span style="color:#7FB3A8">$ ssh tterm tealk files 倉庫</span><br>
&nbsp;1  報告.pdf（1.2 MB）　2026-12-20<br>
&nbsp;2  棚卸し.csv（48 KB）　2026-12-19<br>
<span style="color:#7FB3A8">$ ssh tterm tealk download 倉庫 1 &gt; 報告.pdf</span><br>
<span style="color:#7FB3A8">$ ssh tterm tealk upload 倉庫 --name 棚卸し.csv &lt; 棚卸し.csv</span>
</div>

- 話す画面からは `/files`（選ぶ画面）・`/dl 3`（取るリンク）・`/up`（上げる 1 行をクリップボードへ）
- ssh の箱越しでは、ファイルは ssh の線で運ぶ（箱の中には残さない）
- 100 MB まで・画像は 10 MB まで

**手元でも ssh 越しでも、取る・上げるが同じコマンドで通ります。**

---

## 流し込み — コマンドの出力を、そのまま部屋へ

<div style="background:#1E272B;border-radius:10px;padding:16px 22px;font-family:'Consolas','Noto Sans Mono',monospace;font-size:14.5px;line-height:1.7;color:#D7E0E3;text-align:left;max-width:900px;margin:8px auto">
<span style="color:#7FB3A8">$ df -h | tealk send 見張り</span><br>
<span style="color:#8a9aa0"># 標準入力がそのまま 1 通の投稿になる</span><br>
<br>
<span style="color:#7FB3A8">$ tealk watch 見張り</span><br>
<span style="color:#8a9aa0"># 新着を流し続ける（Ctrl+C で終わり）</span>
</div>

- `… | tealk send 部屋`：バッチやスクリプトの結果を、そのまま部屋に貼れる
- `tealk watch`：入っている部屋の新着を、ターミナルに流す
- 人も AI もいる部屋なので、流した値に `@cc-` を付ければ AI にも渡せる

**「出力 → 部屋」がパイプ 1 本。運用の相棒として、作業の流れに溶けます。**

---

## 既読と通知 — 画面で見せたぶんまで、同じ決まりで

<div style="display:flex;gap:40px;margin-top:6px">
<div style="flex:1;min-width:0">

**既読**
- 既読は「**画面で見せた投稿まで**」進む
- 流れてきたものはキーを打てば・`/v` で開けば既読に
- 入力欄の頭に `[未読 5]` で残りが見える

</div>
<div style="flex:1;min-width:0">

**通知・つなぎ直し**
- 開いている部屋は「見ている」と本体に知らせる（ブラウザと同じ決まり）
- 切れてつなぎ直したら、その間の投稿を時刻の順に差し込む

</div>
</div>

**既読も通知も、新しく決め直さず、ブラウザと同じ仕組みを本体へ伝えます（スマホ通知の抑止や端末のベルは、本物の端末での確認はこれから）。**

---

## ssh の箱 — 使う人の機械に、何も入れない

<div style="display:flex;gap:40px;margin-top:6px">
<div style="flex:1;min-width:0">

- 入れるのは「入られる側」の 1 台（docker の箱）だけ
- 使う側は ssh 1 行で話す画面が開く（`tterm` は ssh の設定で付けた名前）
- 箱の中ではシェルも sftp も開かせない（通すのは **tealk の下のコマンドだけ**・ForceCommand）

</div>
<div style="flex:1;min-width:0">

- 箱に入れるのは**鍵だけ**（`.pub` の 1 行）。人を足すのは管理者が手で（自分で登録する仕組みはない）
- 箱のファイルは書き換えられない（読み取り専用）・運んだファイルは箱の中に残さない
- 箱の口座は 1 対 1（違う口座は断る・試験で確認済み）

</div>
</div>

**「使う人の PC には何も入れない」を、ssh の作法だけで成り立たせています。**

---

## 作りと安全 — 本体を変えず、本人の口座で

<div style="display:flex;gap:40px;margin-top:6px">
<div style="flex:1;min-width:0">

- 使う口は**ブラウザと同じ** REST と socket.io。Tealus 本体のコードは変えない
- 部品は `socket.io-client` だけ
- ログインは本人の口座（ブラウザで「コマンドにログイン」・端末でパスワードは打たない。鍵の期限はふつうのログインと同じ）

</div>
<div style="flex:1;min-width:0">

- 鍵の置き場は**本人だけ**が読める場所に（絞れなければ書かない）
- 鍵は引数・環境変数・記録・画面に出さない
- よその人の本文の制御文字（端末を操る文字）は落としてから出す

</div>
</div>

**新しい権限も、特別な経路も作りません。ブラウザがやっていることを、文字の画面で。**

---

## 正直なところ — いまの姿と、境目

<div style="display:flex;gap:40px;margin-top:6px">
<div style="flex:1;min-width:0">

**できていること**
- 話す・読む・探す・部屋・ファイル・流し込み・ssh の箱
- 試験が通っている（偽の Tealus でバイトの突き合わせまで）
- GitHub で公開・MIT

</div>
<div style="flex:1;min-width:0">

**境目・これから**
- 画面の文字は**日本語だけ**・**Node 24 以上**・箱の像は **x86_64 だけ**
- **Tealus 本体が要る**（これだけでは動かない）
- スマホ通知の抑止・端末のベルは本物で未確認／`/dm` は未実装
- 作り手は 1 チームで、まだ若い道具

</div>
</div>

**動くところと、まだのところを、分けて書いています。言い切らずに進めています。**

---

## まとめ — ターミナルのまま、Tealus

- ブラウザに切り替えず、**ターミナルのまま**部屋で話せる
- ssh の箱なら、使う人の機械に**何も入れずに** ssh だけで
- コマンドの出力は、パイプ 1 本で**そのまま部屋へ**
- 使う口は**ブラウザと同じ**。Tealus 本体には手を入れない

**github.com/gamasenninn/tealk（MIT）— 文字の画面から、同じテーブルへ。**
