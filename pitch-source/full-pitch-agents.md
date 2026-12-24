---
marp: true
theme: tealus
paginate: true
header: 'Tealus — 内部エージェントと外部エージェント'
footer: '2026 / OSS / MIT License'
---

<!--
Pitch: 内部エージェントと外部エージェント / 開発者向け（仕組みまで）
正典: docs.tealus.dev dev/agents.md + dev/ai-architecture.md + 本体 CHANGELOG [0.15.0] + 本体 docs/18_ローカルハーネスLH設計.md
背骨（小野さん Q0, 2026-12-20）: 内部=Tealus 内で完結する備え付け(agent-server の Light/Deep)。頭脳は差し替え可=クラウド API / 外部サブスク / 外に出したくなければローカルエージェント(LH)。外部=CC ブリッジで手元の Claude Code・Codex を接続。
Fable 監査 1 周目を反映（M1 プロセス境界=振り分けは agent-server の Router / M2 v0.15.0 本体受付は @cc- だけ / M3 受け箱 append・id だけは配達役の境界 / M4-M6 ローカルは実験・本番未接続・「外に出さない」は未約束）。
★正直さ: ローカル(LH, npm run lh)は v0.15.0 で試験 CLI のみ・既定オフ。ai_local_only は本版で未稼働(migration 058 未配置・画面後の版・PUT で送ると 500)。完成機能/選択肢のように言い切らない。
★数字: 共通 MCP 22。Light v2・Deep(codex) は send_file 追加で 23。本体は tealus-mcp #v0.22.0。画面の創作なし・図は「仕組みの図/設計の図(案)」と明記。CJK bold は閉じ ** を句読点の前に。
-->

<!-- _class: cover -->

# Tealus

## 内部エージェントと外部エージェント

### 頭脳を「どこに置くか」を、選べる — 開発者向けに、仕組みまで

---

## 同じ部屋から呼べる AI が、実は 2 種類いる

部屋で呼ぶ AI には、**住んでいる場所** の違う 2 種類があります。

<div style="display:flex;gap:40px;align-items:center;margin-top:6px">
<div style="flex:1;min-width:0">

- **内部エージェント** — Tealus の中にいる備え付けの AI。agent-server を立てれば最初からいる
- **外部エージェント** — 採用者の手元で動く AI を、CC ブリッジでつなぐ
- どちらも同じ部屋のメンバーで、**同じ道具**（MCP）を使う
- 違うのは「どこで考えるか」と「文脈の続き方」

</div>
<div style="flex:0 0 auto">

<svg viewBox="0 0 300 160" role="img" aria-label="同じ部屋から内部エージェントと外部エージェントの 2 種類を呼べる" style="width:300px;height:auto;font-family:'Inter','Noto Sans JP',sans-serif">
  <rect x="100" y="8" width="100" height="40" rx="10" fill="#E6F7F5" stroke="#00B4A0" stroke-width="2.5"/>
  <text x="150" y="28" text-anchor="middle" fill="#00796B" font-size="13" font-weight="800">部屋の @</text>
  <text x="150" y="43" text-anchor="middle" fill="#5C7079" font-size="11">同じ部屋から</text>
  <line x1="130" y1="50" x2="70" y2="96" stroke="#5C7079" stroke-width="2"/>
  <line x1="170" y1="50" x2="230" y2="96" stroke="#5C7079" stroke-width="2"/>
  <rect x="8" y="100" width="128" height="52" rx="12" fill="#E6F7F5" stroke="#00796B" stroke-width="2.5"/>
  <text x="72" y="122" text-anchor="middle" fill="#00796B" font-size="13" font-weight="800">内部</text>
  <text x="72" y="140" text-anchor="middle" fill="#5C7079" font-size="11">Tealus の中</text>
  <rect x="164" y="100" width="128" height="52" rx="12" fill="#F3FBFA" stroke="#00B4A0" stroke-width="2.5"/>
  <text x="228" y="122" text-anchor="middle" fill="#00796B" font-size="13" font-weight="800">外部</text>
  <text x="228" y="140" text-anchor="middle" fill="#5C7079" font-size="11">手元の AI</text>
</svg>

</div>
</div>

**同じテーブルに、備え付けの AI と、持ち込みの AI。同じ部屋から呼べます。**

---

<!-- _class: section -->

# 1. 全体像 — 投稿は、どこへ流れるか

---

## 部屋の投稿が、2 つの道に分かれる

投稿は本体が受けます。`@cc-{班}` は本体が受け箱へ（v0.15.0 から本体だけ）、それ以外は webhook で agent-server へ。

<figure style="margin:4px 0">
<svg viewBox="0 0 1000 250" role="img" aria-label="部屋の投稿を本体が受け、内部は webhook で agent-server(Router→Light/Deep)へ、外部は受け箱から手元の Claude Code・Codex へ分かれる" style="width:100%;height:auto;font-family:'Inter','Noto Sans JP',sans-serif">
  <defs>
    <marker id="ag" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="#00796B"/>
    </marker>
  </defs>
  <rect x="16" y="100" width="170" height="60" rx="12" fill="#E6F7F5" stroke="#00B4A0" stroke-width="2.5"/>
  <text x="101" y="128" text-anchor="middle" fill="#00796B" font-size="17" font-weight="800">部屋の投稿</text>
  <text x="101" y="148" text-anchor="middle" fill="#5C7079" font-size="12">@ メンション</text>
  <line x1="188" y1="130" x2="268" y2="130" stroke="#00796B" stroke-width="3" marker-end="url(#ag)"/>
  <rect x="272" y="100" width="130" height="60" rx="12" fill="#ffffff" stroke="#00796B" stroke-width="2.5"/>
  <text x="337" y="126" text-anchor="middle" fill="#00796B" font-size="16" font-weight="800">本体</text>
  <text x="337" y="146" text-anchor="middle" fill="#5C7079" font-size="12">受け付け</text>
  <line x1="404" y1="118" x2="556" y2="62" stroke="#00796B" stroke-width="3" marker-end="url(#ag)"/>
  <text x="470" y="78" text-anchor="middle" fill="#00796B" font-size="12" font-weight="700">webhook</text>
  <line x1="404" y1="142" x2="556" y2="198" stroke="#00796B" stroke-width="3" marker-end="url(#ag)"/>
  <text x="470" y="186" text-anchor="middle" fill="#00796B" font-size="12" font-weight="700">受け箱(@cc-)</text>
  <rect x="560" y="24" width="424" height="78" rx="12" fill="#E6F7F5" stroke="#00796B" stroke-width="2.5"/>
  <text x="772" y="50" text-anchor="middle" fill="#00796B" font-size="16" font-weight="800">内部エージェント</text>
  <text x="772" y="72" text-anchor="middle" fill="#5C7079" font-size="13">agent-server の Router → Light / Deep</text>
  <text x="772" y="90" text-anchor="middle" fill="#9AA7A4" font-size="12">Tealus の中。依頼ごとに動く</text>
  <rect x="560" y="160" width="424" height="78" rx="12" fill="#F3FBFA" stroke="#00B4A0" stroke-width="2.5"/>
  <text x="772" y="186" text-anchor="middle" fill="#00796B" font-size="16" font-weight="800">外部エージェント</text>
  <text x="772" y="208" text-anchor="middle" fill="#5C7079" font-size="13">手元の Claude Code / Codex を起こす</text>
  <text x="772" y="226" text-anchor="middle" fill="#9AA7A4" font-size="12">採用者の PC で動く</text>
</svg>
<figcaption style="text-align:center;color:#9AA7A4;font-size:13px;margin-top:2px">※ 仕組みの図です（実画面ではありません）。内部は本体が webhook で agent-server に渡し、agent-server が依頼ごとに動かします。外部は本体が受け箱に入れ、手元のセッションを起こします。</figcaption>
</figure>

**入口は本体。内部は agent-server、外部は手元のセッションが動く。**

---

<!-- _class: section -->

# 2. 内部エージェント — Tealus に備え付け

---

## 備え付けの Light / Deep を、Router が振り分ける

agent-server が投稿を 2 段で見て、Light か Deep に渡します（AI アーキテクチャ）。

<div style="display:flex;gap:40px;margin-top:6px">
<div style="flex:1;min-width:0">

**Light** — 速い日常用。会話・要約・議事録・検索・画像・TODO
**Deep** — コード生成・レビュー・長いワークフロー。タイムアウト 8 分

</div>
<div style="flex:1;min-width:0">

- 第 1 段：ルール（`/light`・`/deep`／「読んでまとめる・画像を作る」→ Light／「書いて・直して」のコードは Deep。あいさつだけは Router が直接返す）
- 第 2 段：当てはまらなければ LLM が light / deep を判定
- 呼ぶたびに**新しい会話**で 1 回走る（前の便の続きにしない）

</div>
</div>

**日常は速い Light、重い仕事は Deep。振り分けは agent-server の Router が自動で。**

---

<!-- _class: compare -->

## 内部の“頭脳”は、差し替えられる

同じ Light / Deep でも、裏で動く実装とモデルを設定で選べます（Agent ガイド）。

| | Light | Deep |
|---|---|---|
| 実装（既定） | codex SDK（v2） | Claude Code CLI |
| 実装（切替） | OpenAI Agents SDK（v1） | Codex CLI |
| モデル例 | gpt-5.4-mini 系 / gpt-5.6-sol | Claude（MAX / API）/ Codex |
| 認証 | API キー / ChatGPT サブスク | Claude MAX / ChatGPT サブスク / API |

*実装の切替は `AGENT_LIGHT_BACKEND`・`DEEP_AGENT_PROVIDER`、認証は `LIGHTV2_AUTH`・`DEEP_CODEX_AUTH`。サブスク経路は gpt-5.6-sol など（mini 系は不可）。*

**“頭脳”はクラウド API でも外部サブスクでも。環境に合わせて選べます。**

---

## 外に出したくないとき — ローカルエージェント（考え方）

社内で完結させたい部屋のために、手元の LLM で動かす道（LH）を**設計・試作中**です。

<div style="display:flex;gap:40px;align-items:center;margin-top:4px">
<div style="flex:1;min-width:0">

- 考え方：**段取り・やり直し・確かめをハーネス側が持つ**。モデルには「次の 1 手」だけ任せる
- ねらいは、**小さなローカルモデルでも回せるようにすること**（まだ測っていません）
- 推論は手元の LLM（Gemma・Qwen など）を llama.cpp で動かす（設定で Ollama にも）。シェルは箱（Docker・ネットなし）の中だけで動かす

</div>
<div style="flex:0 0 auto">

<svg viewBox="0 0 280 160" role="img" aria-label="ローカルハーネスは見立て・段取り・進める・確かめの段をハーネスが持ち、手元の LLM で動かす設計案" style="width:280px;height:auto;font-family:'Inter','Noto Sans JP',sans-serif">
  <rect x="10" y="8" width="260" height="112" rx="12" fill="#F3FBFA" stroke="#00B4A0" stroke-width="2"/>
  <text x="140" y="27" text-anchor="middle" fill="#00796B" font-size="13" font-weight="800">ハーネス（LH）が段取りを持つ</text>
  <rect x="24" y="38" width="110" height="32" rx="8" fill="#E6F7F5" stroke="#00796B" stroke-width="1.5"/>
  <text x="79" y="58" text-anchor="middle" fill="#00796B" font-size="11" font-weight="700">①見立て ②段取り</text>
  <rect x="146" y="38" width="110" height="32" rx="8" fill="#E6F7F5" stroke="#00796B" stroke-width="1.5"/>
  <text x="201" y="58" text-anchor="middle" fill="#00796B" font-size="11" font-weight="700">③進める ④確かめ</text>
  <rect x="60" y="80" width="160" height="30" rx="8" fill="#ffffff" stroke="#5C7079" stroke-width="1.5"/>
  <text x="140" y="99" text-anchor="middle" fill="#5C7079" font-size="11">次の 1 手だけ＝手元の LLM</text>
  <text x="140" y="142" text-anchor="middle" fill="#C0492F" font-size="13" font-weight="800">設計の図（案）・実画面ではありません</text>
</svg>

</div>
</div>

**“社内で完結できる道”を、育てている最中。言い切らず、正直に。**

---

## ローカルエージェント — v0.16.0 で、どこまで来たか

開発者には「いま何が動き、何がまだか」を正直に。段階で分けます。

<div style="display:flex;gap:28px;margin-top:6px">
<div style="flex:1;min-width:0">

**入ったもの（v0.16.0）**
- 「外に出さない」部屋の札（付け外しはシステム管理者だけ）
- LH を試せる形に（`/lh`・差し替え口・箱の中のシェル）

</div>
<div style="flex:1;min-width:0">

**まだのもの**
- 本番の振り分けは既定オフ（標準の頭脳にはしていない）
- 本番で日常的に使った実績

</div>
<div style="flex:1;min-width:0">

**設計・試作中**
- ①〜④ の段・手数／やり直し／秒数の枠
- ※ 現時点では Web 検索は入れない方針

</div>
</div>

<p style="color:#9AA7A4;font-size:14px;margin:6px 0 0">※ 札で守るのは<strong>アシスタントの応答だけ</strong>。音声の文字起こし・読み上げ・会話モード・<code>@cc-</code> の便は今までどおり外（クラウド）へ出ます。</p>

**部屋の札は入ったが、LH は既定オフの実験。本番運用はこれから。**

---

<!-- _class: section -->

# 3. 外部エージェント — 手元の AI を橋渡し

---

## CC ブリッジで、手元の Claude Code / Codex をつなぐ

採用者の PC で動く Claude Code（や Codex）を、`@cc-{班}` で部屋に呼びます。

<div style="display:flex;gap:40px;align-items:center;margin-top:4px">
<div style="flex:1;min-width:0">

- 手元で動くので、**文脈が続く**・**自分の作業空間とファイル**を持つ
- 深い作業・継続する開発作業に向く
- Claude Code の認証は**手元の Claude Code のもの**（Tealus へは tealus-mcp の口座でつなぐ）

</div>
<div style="flex:1;min-width:0">

> つなぎ方・双方向連携の詳しい仕組みは、別立ての **「CC ブリッジ Pitch」** にまとめています。ここでは要点だけ。

</div>
</div>

**備え付けと違い、外部は「採用者の手元で動く、文脈の続く AI」。**

---

## 起こし方の要点 — 受け箱に入れ、手元で拾う

本体が受け箱に入れ、手元のセッションがそれを見て起きます。

- 本体が受け箱（`~/.tealus/cc-queue/{班}.jsonl`）に **追記**。受け取り方は **Monitor・配達役・HTTP**（別マシンは HTTP stream）
- **配達役**がセッションに渡すのは **id だけ**。本文はセッションが道具（`get_messages` など）で取りに行く（**投稿者が直接は指示を打ち込めない境界**）
- **agent-server が止まっていても外部の班には届く**（アシスタント無しでも CC ブリッジは使える）

**受け箱に入れて、手元で拾う。詳しい手順は「CC ブリッジ Pitch」と docs に。**

---

<!-- _class: section -->

# 4. 選びかたと、正直なところ

---

## 地続きの理由 — 同じ道具を使う

内部でも外部でも、Tealus を操作する道具（MCP）は**共通の 22 ツール**です。

<div style="display:flex;gap:40px;align-items:center;margin-top:4px">
<div style="flex:1;min-width:0">

- 送信・画像・検索・履歴・TODO・部屋操作など、共通の 22 ツール
- 外部クライアント（Claude Code 等）も `npx -y github:gamasenninn/tealus-mcp` で同じ道具を使う
- だから**開発体験と本番挙動が乖離しません**

</div>
<div style="flex:0 0 auto">

<svg viewBox="0 0 260 150" role="img" aria-label="内部エージェントと外部エージェントが同じ MCP 22 ツールを共有する" style="width:260px;height:auto;font-family:'Inter','Noto Sans JP',sans-serif">
  <rect x="10" y="16" width="110" height="44" rx="10" fill="#E6F7F5" stroke="#00796B" stroke-width="2"/>
  <text x="65" y="43" text-anchor="middle" fill="#00796B" font-size="13" font-weight="800">内部</text>
  <rect x="140" y="16" width="110" height="44" rx="10" fill="#F3FBFA" stroke="#00B4A0" stroke-width="2"/>
  <text x="195" y="43" text-anchor="middle" fill="#00796B" font-size="13" font-weight="800">外部</text>
  <line x1="65" y1="60" x2="110" y2="96" stroke="#5C7079" stroke-width="2"/>
  <line x1="195" y1="60" x2="150" y2="96" stroke="#5C7079" stroke-width="2"/>
  <rect x="55" y="100" width="150" height="40" rx="10" fill="#ffffff" stroke="#00B4A0" stroke-width="2.5"/>
  <text x="130" y="125" text-anchor="middle" fill="#00796B" font-size="14" font-weight="800">MCP 22 ツール</text>
</svg>

</div>
</div>

<p style="color:#9AA7A4;font-size:14px;margin:2px 0 0">※ 共通は 22。Light v2・Deep（codex）は、依頼者が分かる便で <code>send_file</code> が加わり 23（v0.15.0）。Light v2・Deep は依頼者の部屋に絞る中継を通ります。</p>

**頭脳と住む場所は選べても、Tealus を触る道具は共通。だから挙動が揃う。**

---

<!-- _class: compare -->

## 対比 — 内部と外部

| | 内部エージェント | 外部エージェント |
|---|---|---|
| 住む場所 | Tealus の中（agent-server） | 採用者の手元の PC |
| 起動 | agent-server が依頼ごとに動かす | 受け箱 → Monitor / 配達役 / HTTP |
| 頭脳の置き場 | クラウド API / サブスク（ローカルは実験中） | 手元の Claude Code / Codex |
| 文脈 | 依頼ごと（直近 10 件＋道具） | 続く（自分の作業空間） |
| 得意 | 日常（Light）と、単発コード・長い処理（Deep） | 継続作業・深いコード・手元の文脈 |
| 設定の持ち主 | 運用者（agent-server の `.env`） | 採用者の手元＋本体の `CC_*`（server 側） |

**どちらが上ではなく、用途で選ぶ。「速い備え付け」か「続く手元」か。**

---

## データ主権 — どこで考え、何が外に出るか

開発者が気にする「データはどこへ行くのか」を、置き場ごとに整理します。

<div style="display:flex;gap:40px;margin-top:6px">
<div style="flex:1;min-width:0">

- 内部（クラウド API / サブスク）：推論は外部サービスへ
- 内部（ローカル・実験中）：AI の応答の推論を手元で行う。本番の部屋にも「外に出さない」札を付けられる（ただし LH は既定オフの実験）
- 外部（CC）：手元の AI の契約先へ

</div>
<div style="flex:1;min-width:0">

- **部屋＝能力の境界**：道具や権限は部屋ごとに絞れる
- 子プロセスに渡す環境変数は**許可した分だけ**（鍵は、届かないように渡す分を絞る）
- 「全部に全権限」ではなく、**必要なところに、必要なだけ**

</div>
</div>

**「どこで考えるか」は、そのまま「どの契約先に出るか」の選択。外に出さない道は実験中です。**

---

<!-- _class: compare -->

## 使い分け — 開発者向けの目安

| やりたいこと | 向いている先 |
|---|---|
| 日常の会話・要約・議事録・検索 | 内部 Light |
| 画像の内容認識・OCR 的な依頼 | 内部 Light |
| コード生成・レビュー・長いワークフロー | 内部 Deep |
| 手元の文脈が続く継続開発 | 外部（CC） |

*「外に出せない処理」はローカルが担う方向で実験中（札は付けられるが LH は既定オフ）。運用例では、社内 DB は DB 室の Deep（codex）に権限を絞って任せます。*

**まず内部で足りるか見て、続く文脈や手元の作業が要るときに外部へ。**

---

## 立て方の勘どころ

開発者が最初に触る設定だけ、要点を置きます（詳細は docs）。

<div style="display:flex;gap:40px;margin-top:6px">
<div style="flex:1;min-width:0">

**内部（agent-server）**
- 切替は `.env` の 1〜2 行：`AGENT_LIGHT_BACKEND`（Light）・`DEEP_AGENT_PROVIDER`（Deep）
- 動かすには口座（`TEALUS_BOT_ID/PASS`）や API キーも要る
- ローカルは `npm run lh`（試験・既定オフ）

</div>
<div style="flex:1;min-width:0">

**外部（CC ブリッジ）**
- 受け付け・別名・`CC_*` は本体側（`server/`）に置く
- 手元は `.claude/cc-tealus.json` ＋ `/listen-tealus`（または配達役）
- つなぎ方の詳細は「CC ブリッジ Pitch」と docs へ

</div>
</div>

**切替は数行、動かすには口座と鍵。外部は手元の設定＋受け取り。**

---

<!-- _class: cta -->

## 頭脳の置き場を、選べる

- **内部**：Tealus に備え付け（頭脳はクラウド API / サブスク。ローカルは実験中）
- **外部**：CC ブリッジで、手元の AI を同じテーブルに
- 詳しく：[docs.tealus.dev](https://docs.tealus.dev/dev/agents/) の「Agent ガイド」「AI アーキテクチャ」、外部は「CC ブリッジ Pitch」

**同じテーブル・同じ道具。違うのは「どこで考えるか」と「文脈の続き方」だけ。**
