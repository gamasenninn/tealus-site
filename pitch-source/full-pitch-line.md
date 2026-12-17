---
marp: true
theme: tealus
paginate: true
header: 'Tealus — LINE Bridge 連携'
footer: '2026 / OSS / MIT License'
---

<!--
Pitch: LINE Bridge 連携 / 採用検討者・情シス向け
正典: docs.tealus.dev/guide/integration/line-bridge.md + faq.md + 本体 docs/setup-line-bridge.md + guide/basic/voice.md + guide/*/media.md + admin/dictionary.md
背骨: 『LINE で送って、Tealus に残す』。アプリは LINE のまま、記録と検索/AI は Tealus。UC1=現場・協力会社の報告を 1 部屋に集める / UC3=音声→自動文字起こし→検索/AI。
小野さん依頼 (2026-12-17, ドキュメント検証ルーム)。Fable と共同レビュー → docs 照合して正直化。
★ 既存グループは使えない(LINE 仕様)→新規グループ必須。★ 送信者は「LINE Bridge」+本文頭に [氏名@グループ名]。★ スクショは Tealus の通常例(LINE 由来の見た目とは送信者表示が違う)。★ 受け取りだけ(一方通行)。★ 辞書は文字起こしに inject(人の修正履歴から gate 付きで育つ)。★ 複利の言い切り禁止。★ 音声文字起こし既定 OpenAI(外部)。
実スクショ (docs/images/screens) + 自作の流れ図 + Aivis 音声。画面を創作しない。
-->

<!-- _class: cover -->

# Tealus

## LINE で送って、Tealus に残す

### 流れていた会話が、あとで効く記録になる — LINE Bridge 連携

---

## Tealus は、LINE を置き換えません

足すのは “記録” と “AI” です。使うアプリは、LINE のまま。

<div style="display:flex;gap:44px;align-items:center;margin-top:6px">
<div style="flex:1;min-width:0">

- 社員が使うアプリは **LINE のまま**（覚え直すツールはありません）
- **新しいアプリを全員に入れてもらう必要はありません**
- Tealus は**受け取るだけ**。返事は、今までどおり LINE で
- 変わるのは “あとで” — 送ったものが、Tealus 側で**検索と AI の対象**に

</div>
<div style="flex:0 0 auto">

<svg viewBox="0 0 300 150" role="img" aria-label="LINE はそのまま使い、裏の Tealus が記録と AI を足す" style="width:300px;height:auto;font-family:'Inter','Noto Sans JP',sans-serif">
  <rect x="20" y="20" width="120" height="110" rx="14" fill="#E9F9EE" stroke="#06C755" stroke-width="2.5"/>
  <text x="80" y="60" text-anchor="middle" fill="#2C2C2C" font-size="18" font-weight="800">LINE</text>
  <text x="80" y="86" text-anchor="middle" fill="#5B6B68" font-size="12">送る側は</text>
  <text x="80" y="104" text-anchor="middle" fill="#5B6B68" font-size="12">そのまま</text>
  <rect x="160" y="20" width="120" height="110" rx="14" fill="#E6F7F5" stroke="#00B4A0" stroke-width="2.5"/>
  <text x="220" y="56" text-anchor="middle" fill="#00796B" font-size="15" font-weight="800">Tealus</text>
  <text x="220" y="80" text-anchor="middle" fill="#5B6B68" font-size="12">記録</text>
  <text x="220" y="100" text-anchor="middle" fill="#5B6B68" font-size="12">＋ 検索 / AI</text>
</svg>

</div>
</div>

**新しいアプリに全員を移す、はしなくていい。始めるのは、グループ 1 つから。**

---

## どういう仕組み？ — 受け取り専用のブリッジ

公式アカウント（bot）が入った LINE グループの投稿を、Tealus の部屋へ流し込みます。

<figure style="margin:6px 0">
<svg viewBox="0 0 1000 150" role="img" aria-label="公式アカウントが入った LINE グループから webhook で Tealus の部屋へ、一方通行で取り込む" style="width:100%;height:auto;font-family:'Inter','Noto Sans JP',sans-serif">
  <defs>
    <marker id="ar" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="#00796B"/>
    </marker>
  </defs>
  <rect x="10" y="30" width="360" height="90" rx="14" fill="#E9F9EE" stroke="#06C755" stroke-width="2.5"/>
  <text x="190" y="70" text-anchor="middle" fill="#2C2C2C" font-size="20" font-weight="800">公式アカウント入りの</text>
  <text x="190" y="98" text-anchor="middle" fill="#5B6B68" font-size="16">LINE グループ</text>
  <line x1="378" y1="75" x2="618" y2="75" stroke="#00796B" stroke-width="3" marker-end="url(#ar)"/>
  <text x="498" y="60" text-anchor="middle" fill="#00796B" font-size="15" font-weight="700">webhook で受け取り</text>
  <text x="498" y="98" text-anchor="middle" fill="#9AA7A4" font-size="13">（一方通行）</text>
  <rect x="628" y="30" width="360" height="90" rx="14" fill="#E6F7F5" stroke="#00B4A0" stroke-width="2.5"/>
  <text x="808" y="70" text-anchor="middle" fill="#00796B" font-size="21" font-weight="800">Tealus の部屋</text>
  <text x="808" y="98" text-anchor="middle" fill="#5B6B68" font-size="15">メッセージとして残る</text>
</svg>
<figcaption style="text-align:center;color:#9AA7A4;font-size:13px;margin-top:2px">※ これは仕組みの図です（実画面ではありません）。取り込めるのは 7 種（テキスト／写真／音声／動画／ファイル／スタンプ／位置）。</figcaption>
</figure>

**向きは LINE → Tealus の一方通行。Tealus から LINE へは送れません。**

---

## 現場・協力会社の報告を、1 つの部屋に集める

現場や協力会社の人がグループに送る写真・音声・位置が、そのまま部屋に集まります。

<div style="display:flex;gap:44px;align-items:center;margin-top:4px">
<div style="flex:1;min-width:0">

- 送り手は、**LINE の操作はいつもどおり**（新しく覚えることはありません）
- まとめて送った写真は、**基本 1 件**にまとまって届きます
- LINE での**引用返信**も、Tealus で返信として届きます

</div>
<div style="flex:0 0 auto">

<svg viewBox="0 0 290 150" role="img" aria-label="1 つの LINE グループの中の複数の人の投稿が、Tealus の一つの部屋に集まる" style="width:290px;height:auto;font-family:'Inter','Noto Sans JP',sans-serif">
  <defs>
    <marker id="ar2" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="#00796B"/>
    </marker>
  </defs>
  <rect x="6" y="6" width="132" height="138" rx="12" fill="#F2FCF5" stroke="#06C755" stroke-width="2"/>
  <text x="72" y="24" text-anchor="middle" fill="#2C2C2C" font-size="12" font-weight="800">LINE グループ</text>
  <rect x="18" y="34" width="108" height="28" rx="8" fill="#E9F9EE" stroke="#06C755" stroke-width="1.5"/>
  <text x="72" y="52" text-anchor="middle" fill="#2C2C2C" font-size="12" font-weight="700">現場 A</text>
  <rect x="18" y="68" width="108" height="28" rx="8" fill="#E9F9EE" stroke="#06C755" stroke-width="1.5"/>
  <text x="72" y="86" text-anchor="middle" fill="#2C2C2C" font-size="12" font-weight="700">協力会社 B</text>
  <rect x="18" y="102" width="108" height="28" rx="8" fill="#E9F9EE" stroke="#06C755" stroke-width="1.5"/>
  <text x="72" y="120" text-anchor="middle" fill="#2C2C2C" font-size="12" font-weight="700">現場 C</text>
  <line x1="140" y1="75" x2="186" y2="75" stroke="#00796B" stroke-width="2.5" marker-end="url(#ar2)"/>
  <rect x="190" y="50" width="94" height="50" rx="12" fill="#E6F7F5" stroke="#00B4A0" stroke-width="2.5"/>
  <text x="237" y="72" text-anchor="middle" fill="#00796B" font-size="13" font-weight="800">1 つの</text>
  <text x="237" y="90" text-anchor="middle" fill="#00796B" font-size="13" font-weight="800">部屋へ</text>
</svg>

</div>
</div>

**「新しいアプリは覚えたくない」人にも、LINE のまま参加してもらえます。**

---

## そのまま “部屋” に残る

LINE から届いた写真や音声は、Tealus の部屋に、メッセージとして残ります。

<div style="display:flex;gap:40px;align-items:center;margin-top:2px">
<div style="flex:1;min-width:0">

- 写真は**サムネイル付き**。複数枚は**基本 1 件**に（下の「全○枚」でまとめて保存）
- LINE 由来だと、**送信者は「LINE Bridge」**、本文の頭に **[名前＠グループ名]** が付きます
- だから、**どのグループの誰の発言か**は、ちゃんと分かります

</div>
<img src="img/media-grid.png" alt="部屋に並んだ写真（窓口・倉庫・予約表の 3 枚が 1 件）と、その下の音声メッセージ" style="flex:0 0 auto;max-width:285px;max-height:320px;width:auto;height:auto;border-radius:14px;box-shadow:0 8px 28px rgba(22,33,46,.16);border:1px solid #DCE6E4">
</div>

<p style="color:#9AA7A4;font-size:13px;margin:2px 0 0">※ 右の画面は Tealus の通常の例です（LINE 由来は上記のとおり送信者の表示が異なります）。</p>

**送られるたびに、部屋に “記録” として積まれていきます。**

---

## 取り込めるもの — 7 種

LINE 上の操作が、Tealus ではこうなります（docs: LINE Bridge 連携）。

<div style="display:flex;gap:44px;margin-top:6px">
<div style="flex:1;min-width:0">

- **テキスト** → そのまま本文に
- **写真** → サムネイル付き（複数は基本 1 件に）
- **音声** → **自動で文字起こし**
- **動画** → サムネイル付き

</div>
<div style="flex:1;min-width:0">

- **ファイル** → 元のファイル名のまま（MD / CSV / TXT などはその場でプレビュー）
- **スタンプ** → 画像として（公式スタンプ。動くものは静止画）
- **位置情報** → **地図リンク付き**（Google マップ）

</div>
</div>

**文字だけでなく、現場で撮った写真・録った音声まで、主な 7 種が入ります。**

---

## 録ったきりの音声が、「読める記録」になる

LINE のボイスメッセージは、Tealus で**自動的に文字起こし**されます。

<div style="display:flex;gap:44px;align-items:center;margin-top:4px">
<div style="flex:1;min-width:0">

- 聞き返さなくても、**本文として読めます**
- 読めるから、**あとで検索でも見つかります**
- 読み違いは出ますが、**あとから直せます**（次の画面）

</div>
<div style="flex:0 0 auto">

<svg viewBox="0 0 280 140" role="img" aria-label="音声が文字起こしされて、読めて探せるテキストになる流れ" style="width:280px;height:auto;font-family:'Inter','Noto Sans JP',sans-serif">
  <defs>
    <marker id="ar3" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="#00796B"/>
    </marker>
  </defs>
  <circle cx="45" cy="70" r="30" fill="#E6F7F5" stroke="#00B4A0" stroke-width="2.5"/>
  <text x="45" y="66" text-anchor="middle" font-size="20">🔈</text>
  <text x="45" y="86" text-anchor="middle" fill="#5B6B68" font-size="11">音声</text>
  <line x1="82" y1="70" x2="120" y2="70" stroke="#00796B" stroke-width="2.5" marker-end="url(#ar3)"/>
  <rect x="128" y="44" width="142" height="52" rx="12" fill="#F3FBFA" stroke="#00B4A0" stroke-width="2"/>
  <text x="199" y="68" text-anchor="middle" fill="#00796B" font-size="14" font-weight="800">読めるテキスト</text>
  <text x="199" y="86" text-anchor="middle" fill="#5B6B68" font-size="11">検索にも乗る</text>
</svg>

</div>
</div>

**「録ったけど誰も聞き返さない」音声が、あとで読めて・探せるようになります。**

---

## 音声は、こう残る

再生ボタンと、文字起こしの本文が、同じ部屋に、一緒に残ります。

<div style="display:flex;gap:44px;align-items:center;margin-top:4px">
<div style="flex:1;min-width:0">

- 上に**再生**、下に**文字起こし本文**
- 下の「**編集**」から、文字起こしを直せます
- 読み違い（例: 見本次郎 → ミホンツギロウ）も、編集で直せます

</div>
<img src="img/voice-bubble.png" alt="音声メッセージの吹き出し（再生ボタンと時間、下に文字起こし本文、編集・再文字起こしのリンク）" style="flex:0 0 auto;max-width:320px;max-height:270px;width:auto;height:auto;border-radius:14px;box-shadow:0 8px 28px rgba(22,33,46,.16);border:1px solid #DCE6E4">
</div>

<p style="color:#9AA7A4;font-size:13px;margin:2px 0 0">※ 画面は Tealus の通常の例です（LINE 由来は送信者が「LINE Bridge」になります）。</p>

**声のメモが、そのまま読める・探せるテキストになります。**

---

## あとで、探せる

取り込まれた投稿は、Tealus の検索の対象になります。

<div style="display:flex;gap:44px;align-items:center;margin-top:4px">
<div style="flex:1;min-width:0">

- キーワードで探して、**その発言へジャンプ**
- 参加中の**全部屋が対象**。音声の**文字起こしも探せます**
- 「あの現場の連絡、いつだっけ」が、見つかる

</div>
<img src="img/search-results.png" alt="全ルーム検索の結果（キーワードがハイライトされ、該当発言へ飛べる）" style="flex:0 0 auto;max-width:295px;max-height:300px;width:auto;height:auto;border-radius:14px;box-shadow:0 8px 28px rgba(22,33,46,.16);border:1px solid #DCE6E4">
</div>

<p style="color:#9AA7A4;font-size:13px;margin:2px 0 0">※ 画面は Tealus の通常の検索例です。検索の対象は、本文と文字起こしです。</p>

**LINE では流れて消えていた連絡が、あとから引けるようになります。**

---

## 検索だけでなく、AI にも聞ける

取り込まれた会話は、Tealus の AI エージェントにも渡せます。

<div style="display:flex;gap:44px;align-items:center;margin-top:4px">
<div style="flex:1;min-width:0">

- **AI エージェントを設定していれば**、頼んで会話を要約してもらえます（🤖 / @アシスタント）
- 文字起こしには、**社内の業務辞書**（固有名詞など）が使われます
- 人が文字起こしを直すと、その履歴から**辞書が少しずつ育ちます**

</div>
<img src="img/agent-panel.png" alt="エージェントに聞くパネル（宛先と最近の指示）" style="flex:0 0 auto;max-width:245px;max-height:320px;width:auto;height:auto;border-radius:14px;box-shadow:0 8px 28px rgba(22,33,46,.16);border:1px solid #DCE6E4">
</div>

<p style="color:#9AA7A4;font-size:13px;margin:2px 0 0">※ 画面は Tealus の通常の例です。AI エージェントは、設定している環境で使えます。</p>

**LINE に流れていた現場の声が、あとで読める・聞ける記録として残っていきます。**

---

## 正直な線 — 知っておくこと／要るもの

<div style="display:flex;gap:44px;margin-top:2px">
<div style="flex:1;min-width:0">

**知っておくこと**

- **受け取りだけ**。LINE へは送れません
- **今ある LINE グループは使えません**。公式アカウント入りの**新しいグループを 1 つ**作ります（LINE の仕様）
- 過去ログの**移行ではありません**（つないだ後から）
- LINE で**取り消しても**、Tealus には残ります

</div>
<div style="flex:1;min-width:0">

**始めるのに要るもの**

- LINE 公式アカウント ＋ Messaging API
- **サーバー管理者**による設定（管理画面はまだ）＋ 外部 HTTPS の URL
- 取り込み用の**アカウント**（機械の口座）を部屋に入れる
- 音声の文字起こしは**既定で OpenAI**（外部に出ます・切替可）

</div>
</div>

**「LINE の会話を Tealus に貯めていく」— できる範囲を、正直に。**

---

<!-- _class: cta -->

## まずは、ひとつ新しいグループを作って

- **概念と、つなぎ方へのリンク**: [docs.tealus.dev](https://docs.tealus.dev/guide/integration/line-bridge/) の「LINE Bridge 連携」
- 手順の詳細（開発者向け）も、そこから辿れます

**全部を一度に移さなくて大丈夫。1 つの新しいグループで、“あとで効く” を試してください。**
