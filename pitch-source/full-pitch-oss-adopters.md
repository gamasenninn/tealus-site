---
marp: true
theme: tealus
paginate: true
header: 'Tealus — 人と AI が同じテーブルで働く社内 messenger'
footer: '2026 / OSS / MIT License'
---
<!--
Full Pitch: OSS 採用検討者向け (Audience 1)
想定尺: 30-45 分 (本編 35 分 + Q&A 10 分)
想定 audience: 個人開発者、SMB の技術者 (CTO / アーキテクト含む)、社内 IT 担当
想定場面: tech meetup / 採用説明会 / プライベート紹介
スライド構成: ~45 slides

引用元 (Phase 0 共通素材):
- elevator-pitches.md (主軸メッセージ)
- philosophy.md (Section 1-2 の思想)
- numbers.md (Section 8 の数字)
- architecture-summary.md (Section 4 のアーキ)
- demo-scenarios.md (Section 3 の Demo)
-->

<!-- _class: cover -->

# Tealus

## 人と AI が同じテーブルで働く社内 messenger

### NAS 1 台に Docker でデプロイ。データは社内に置いたまま

<!--
[スピーカーノート]
最初の 5 秒で「Tealus とは何か」を渡す。
- 「人と AI」: 既存 messenger は人 vs 人、Tealus は **対等な混合チーム**
- 「同じテーブル」: 別レイヤーではなく、同じ messenger に並んで働く
- 「自社の NAS で動く」: SaaS ではなく、データは手元
- 「OSS」: 透明、自分達でいじれる、信頼

Audience の関心軸 = 「自社で運用できる、AI 標準装備の messenger」
-->

---
## 今日のお話 (35 min)

1. なぜ Tealus が必要か (5 min)
2. Tealus の 4 つの設計柱 (5 min)
3. **Demo** (10 min)
4. アーキテクチャ (4 min)
5. 競合比較 (3 min)
6. 採用方法とコスト (4 min)
7. Roadmap (2 min)
8. 数字と透明性 (2 min)

---
<!-- _class: section -->

# 1. なぜ Tealus が必要か

---
<!-- _class: compare -->

## 既存社内 messenger の 3 つの限界

| | LINE WORKS / LINE | Slack / Teams | Mattermost / Rocket.Chat |
|---|:---:|:---:|:---:|
| データ主権 | ❌ | △ | ✅ |
| AI ネイティブ設計 | △ (別製品) | △ (後付け bot) | △ |
| 使うほど賢くなる | ❌ | ❌ | ❌ |

*2026-11・当方調べ。各製品の標準機能で比較（△ = 追加契約・プラグインで可）*

→ **3 つを同時に満たすものは、見当たりませんでした**

---
## 限界 1: 会話も音声も、社外のサーバーにある

- 業務メモ、音声、議論はすべて **SaaS のサーバー上**
- AI 連携も「**SaaS が AI に渡す**」形式
- データの扱いは SaaS の規約しだいで、自社では決められない
- SaaS が outage、ポリシー変更、値上げした時、止まる

**自社のデータは自社で持ちたい**

---
## 限界 2: AI は、あとから繋いだ bot のまま

- 既存 messenger は **人と人のコミュニケーション**のために設計
- AI は **bot として接続される後付けの存在**
- 設計の最初から AI を考慮していない
- AI と人が対等に働く設計にはなっていない

**AI ネイティブな messenger が必要**

---
## 限界 3: 溜まるだけで、賢くはならない

- 既存 messenger は **使い込むほど蓄積するが、賢くなりはしない**
- タグ付け、整理、議事録は手動
- AI 連携も「便利だが永続的に賢くなる」構造を持たない
- 「賢く」したいと、追加の契約や別ツールが必要になりがち

**使うほど成長する messenger が欲しい**

---
<!-- _class: section -->

# 2. Tealus の 4 つの設計柱

---
## 4 つの柱

<figure style="margin:0">
<svg viewBox="0 0 1180 460" role="img" aria-label="Self-hosted, AI-Native, Self-Improving, Phased Evolution の4本柱が Tealus を同時に支える" style="width:100%;height:auto;font-family:'Inter','Noto Sans JP',sans-serif">
  <rect x="150" y="18" width="880" height="56" rx="10" fill="#00B4A0"/>
  <text x="590" y="55" text-anchor="middle" fill="#FFFFFF" font-size="29" font-weight="800">Tealus</text>
  <rect x="115" y="94" width="200" height="300" rx="10" fill="#FFFFFF" stroke="#DCE6E4" stroke-width="2"/>
  <rect x="175" y="114" width="80" height="30" rx="15" fill="#E6F7F5"/>
  <text x="215" y="135" text-anchor="middle" fill="#00796B" font-size="18" font-weight="700">柱 1</text>
  <text x="215" y="212" text-anchor="middle" fill="#16212E" font-size="23" font-weight="800">Self-hosted</text>
  <text x="215" y="260" text-anchor="middle" fill="#253238" font-size="20">データ主権</text>
  <rect x="365" y="94" width="200" height="300" rx="10" fill="#FFFFFF" stroke="#DCE6E4" stroke-width="2"/>
  <rect x="425" y="114" width="80" height="30" rx="15" fill="#E6F7F5"/>
  <text x="465" y="135" text-anchor="middle" fill="#00796B" font-size="18" font-weight="700">柱 2</text>
  <text x="465" y="212" text-anchor="middle" fill="#16212E" font-size="23" font-weight="800">AI-Native</text>
  <text x="465" y="260" text-anchor="middle" fill="#253238" font-size="20">AI と人の対等</text>
  <rect x="615" y="94" width="200" height="300" rx="10" fill="#FFFFFF" stroke="#DCE6E4" stroke-width="2"/>
  <rect x="675" y="114" width="80" height="30" rx="15" fill="#E6F7F5"/>
  <text x="715" y="135" text-anchor="middle" fill="#00796B" font-size="18" font-weight="700">柱 3</text>
  <text x="715" y="212" text-anchor="middle" fill="#16212E" font-size="21" font-weight="800">Self-Improving</text>
  <text x="715" y="260" text-anchor="middle" fill="#253238" font-size="19">使うほど賢くなる</text>
  <rect x="865" y="94" width="200" height="300" rx="10" fill="#FFFFFF" stroke="#DCE6E4" stroke-width="2"/>
  <rect x="925" y="114" width="80" height="30" rx="15" fill="#E6F7F5"/>
  <text x="965" y="135" text-anchor="middle" fill="#00796B" font-size="18" font-weight="700">柱 4</text>
  <text x="965" y="198" text-anchor="middle" fill="#16212E" font-size="22" font-weight="800">Phased</text>
  <text x="965" y="226" text-anchor="middle" fill="#16212E" font-size="22" font-weight="800">Evolution</text>
  <text x="965" y="268" text-anchor="middle" fill="#253238" font-size="19">段階的に進化</text>
  <text x="965" y="296" text-anchor="middle" fill="#5C7079" font-size="14">Phase 1-4 実装済・5 は構想</text>
  <rect x="100" y="402" width="980" height="10" rx="5" fill="#00796B"/>
</svg>
</figure>

これらを **同時に狙っている** messenger は、ほかにあまりありません。

---
## 柱 1: 自社の NAS で動く — Self-hosted

- **自社の NAS / Linux / Mac で動く**
- Docker compose 1 コマンド (`docker-compose -f docker-compose.full.yml up`)
- 対応: Synology / QNAP / UGREEN / 一般 Linux / Mac mini
- メッセージも音声も **手元に保存**（文字起こし・整形は OpenAI API を使用、設定で無効化可）
- メッセージのやり取りは外部 SaaS が止まっても動く（AI 機能は OpenAI 障害時は止まる）

---
## 柱 2: AI が最初からメンバー — AI-Native

- 設計の最初から **AI を前提**
- MCP (Model Context Protocol) で **22 ツール** が統一 interface
- **Light agent** (gpt-4o-mini) と **Deep agent** (Claude Code) 両方統合
- 業務メモは **AI の組織記憶**、過去議論を AI が引ける
- AI も部屋の作成・削除ができる (`create_room` / `delete_room`)

→ **AI が「対等なメンバー」として messenger 内で働く**

---
## 柱 3: 直した分だけ、組織の言葉を覚える

- 文字起こしの編集履歴 = **無料のラベル付き訓練データ**
- AI が編集ペアから **組織固有 alias** を自動学習
- vocabulary / guidelines は外部 JSON、組織ごとに自然進化
- 「使うほど」を、抽象ではなく **実運用で確認**（編集履歴から組織語彙を自動学習）

→ **時間とともに organization-specific に育つ**

---
## 柱 4: 乗り換えずに、段階的に育てる

<figure style="margin:0">
<svg viewBox="0 0 1180 400" role="img" aria-label="Phase 1 から 5 へ段階的に成長する一つの project。Phase 1-4 は実装済、Phase 5 は構想" style="width:100%;height:auto;font-family:'Inter','Noto Sans JP',sans-serif">
  <defs><marker id="p13a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#00B4A0"/></marker></defs>
  <rect x="18" y="276" width="210" height="96" rx="10" fill="#FFFFFF" stroke="#DCE6E4" stroke-width="2"/>
  <rect x="83" y="286" width="80" height="26" rx="13" fill="#E6F7F5"/>
  <text x="123" y="304" text-anchor="middle" fill="#00796B" font-size="14" font-weight="700">Phase 1</text>
  <text x="123" y="334" text-anchor="middle" fill="#16212E" font-size="17" font-weight="700">人と人のメッセージ</text>
  <rect x="247" y="228" width="210" height="96" rx="10" fill="#FFFFFF" stroke="#DCE6E4" stroke-width="2"/>
  <rect x="312" y="238" width="80" height="26" rx="13" fill="#E6F7F5"/>
  <text x="352" y="256" text-anchor="middle" fill="#00796B" font-size="14" font-weight="700">Phase 2</text>
  <text x="352" y="286" text-anchor="middle" fill="#16212E" font-size="17" font-weight="700">より豊かに</text>
  <text x="352" y="306" text-anchor="middle" fill="#5C7079" font-size="12">スタンプ・音声</text>
  <text x="352" y="322" text-anchor="middle" fill="#5C7079" font-size="12">リアクション・文字起こし</text>
  <rect x="476" y="180" width="210" height="96" rx="10" fill="#FFFFFF" stroke="#DCE6E4" stroke-width="2"/>
  <rect x="541" y="190" width="80" height="26" rx="13" fill="#E6F7F5"/>
  <text x="581" y="208" text-anchor="middle" fill="#00796B" font-size="14" font-weight="700">Phase 3</text>
  <text x="581" y="238" text-anchor="middle" fill="#16212E" font-size="17" font-weight="700">AI が対等に参加</text>
  <text x="581" y="258" text-anchor="middle" fill="#5C7079" font-size="12">メンバーとして</text>
  <rect x="705" y="132" width="210" height="96" rx="10" fill="#FFFFFF" stroke="#DCE6E4" stroke-width="2"/>
  <rect x="770" y="142" width="80" height="26" rx="13" fill="#E6F7F5"/>
  <text x="810" y="160" text-anchor="middle" fill="#00796B" font-size="14" font-weight="700">Phase 4</text>
  <text x="810" y="190" text-anchor="middle" fill="#16212E" font-size="17" font-weight="700">声で繋がる</text>
  <text x="810" y="210" text-anchor="middle" fill="#5C7079" font-size="12">通話・トランシーバー・TTS</text>
  <rect x="934" y="84" width="210" height="96" rx="10" fill="#F4F9F8" stroke="#DCE6E4" stroke-width="2" stroke-dasharray="6 4"/>
  <rect x="999" y="94" width="80" height="26" rx="13" fill="#E6F7F5"/>
  <text x="1039" y="112" text-anchor="middle" fill="#00796B" font-size="14" font-weight="700">Phase 5</text>
  <text x="1039" y="142" text-anchor="middle" fill="#16212E" font-size="17" font-weight="700">感謝を交換</text>
  <text x="1039" y="162" text-anchor="middle" fill="#5C7079" font-size="12">感謝経済・ブロックチェーン</text>
  <text x="1134" y="106" text-anchor="end" fill="#C8553D" font-size="12" font-weight="700">構想</text>
  <line x1="228" y1="300" x2="247" y2="276" stroke="#00B4A0" stroke-width="2.4" marker-end="url(#p13a)"/>
  <line x1="457" y1="252" x2="476" y2="228" stroke="#00B4A0" stroke-width="2.4" marker-end="url(#p13a)"/>
  <line x1="686" y1="204" x2="705" y2="180" stroke="#00B4A0" stroke-width="2.4" marker-end="url(#p13a)"/>
  <line x1="915" y1="156" x2="934" y2="132" stroke="#00B4A0" stroke-width="2.4" marker-end="url(#p13a)"/>
  <text x="590" y="372" text-anchor="middle" fill="#5C7079" font-size="15">同じ messenger / 同じ DB / 同じ思想 — 乗り換えずに連続</text>
</svg>
</figure>

各 Phase は **同じ messenger / 同じ DB / 同じ思想**で連続。
→ 買い替えではなく **1 つの project が成長**する。

---
<!-- _class: section demo -->

# 3. Demo

## Scenario: 業務無線 → AI 文字起こし → 検索 → 自動学習

---
## Setup

- 農機販売店の業務メモルーム
- 過去 1 ヶ月の業務無線が文字起こし済
- vocabulary 37 件、guidelines 9 件（2026-04 時点の実データ）

---
## Step 1: 録音 (live)

🎤 「**ガマさん、ビレッジ側の田植機を取りに来てください**」

<figure style="margin:0">
<svg viewBox="0 0 1180 400" role="img" aria-label="音声を Whisper が raw_text に転写し、約5秒の AI 整形（vocabulary 適用）で formatted_text に正規化される流れ" style="width:100%;height:auto;font-family:'Inter','Noto Sans JP',sans-serif">
  <defs><marker id="p16a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="8" markerHeight="8" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#00B4A0"/></marker></defs>
  <rect x="340" y="12" width="500" height="46" rx="23" fill="#E6F7F5" stroke="#00B4A0" stroke-width="2"/>
  <text x="590" y="41" text-anchor="middle" fill="#00796B" font-size="18" font-weight="700">音声入力 — 業務メモ ルーム / 12:34:59</text>
  <line x1="590" y1="58" x2="590" y2="96" stroke="#5C7079" stroke-width="2" marker-end="url(#p16a)"/>
  <rect x="210" y="98" width="760" height="94" rx="10" fill="#FFFFFF" stroke="#DCE6E4" stroke-width="2"/>
  <text x="232" y="128" fill="#5C7079" font-size="15" font-weight="700">raw_text</text>
  <text x="318" y="128" fill="#5C7079" font-size="14">Whisper の素直な転写</text>
  <text x="590" y="168" text-anchor="middle" font-size="23"><tspan fill="#C8553D" font-weight="700">カナさん</tspan><tspan fill="#253238">、</tspan><tspan fill="#C8553D" font-weight="700">ヴィレッジ</tspan><tspan fill="#253238">側の</tspan><tspan fill="#C8553D" font-weight="700">タウン駅</tspan><tspan fill="#253238">を取りに来てください</tspan></text>
  <line x1="590" y1="194" x2="590" y2="244" stroke="#00B4A0" stroke-width="2.4" marker-end="url(#p16a)"/>
  <rect x="628" y="200" width="300" height="34" rx="17" fill="#E6F7F5"/>
  <text x="778" y="222" text-anchor="middle" fill="#00796B" font-size="15" font-weight="700">～5 秒・AI 整形（vocabulary）</text>
  <rect x="210" y="246" width="760" height="94" rx="10" fill="#E6F7F5" stroke="#00B4A0" stroke-width="2.5"/>
  <text x="232" y="276" fill="#00796B" font-size="15" font-weight="700">formatted_text</text>
  <text x="372" y="276" fill="#5C7079" font-size="14">vocabulary 適用後</text>
  <text x="590" y="316" text-anchor="middle" font-size="23"><tspan fill="#00796B" font-weight="800">ガマさん</tspan><tspan fill="#253238">、</tspan><tspan fill="#00796B" font-weight="800">ビレッジ</tspan><tspan fill="#253238">側の</tspan><tspan fill="#00796B" font-weight="800">田植機</tspan><tspan fill="#253238">を取りに来てください</tspan></text>
</svg>
</figure>

---
## Step 2: vocabulary なし vs あり

| | Whisper raw_text | AI 整形 formatted_text |
|---|---|---|
| 人名 | カナさん ← 誤認 | ガマさん |
| 地名 | ヴィレッジ側 | ビレッジ側 |
| 機材 | タウン駅 ← 完全に外す | 田植機 |

**Whisper は汎用、Tealus は組織固有 vocabulary で正規化**

---
## Step 3: 検索 (search_messages MCP)

<figure style="margin:0">
<svg viewBox="0 0 1180 410" role="img" aria-label="vocabulary なしだと表記が散らばり検索が引けない。vocabulary ありだと formatted_text に正規化され一度の検索で30件以上ヒットする比較" style="width:100%;height:auto;font-family:'Inter','Noto Sans JP',sans-serif">
  <defs><marker id="p18a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="8" markerHeight="8" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#5C7079"/></marker></defs>
  <text x="300" y="34" text-anchor="middle" fill="#5C7079" font-size="19" font-weight="700">vocabulary なし</text>
  <line x1="595" y1="20" x2="595" y2="400" stroke="#DCE6E4" stroke-width="2"/>
  <text x="890" y="34" text-anchor="middle" fill="#00796B" font-size="19" font-weight="700">vocabulary あり（正規化）</text>
  <rect x="60" y="70" width="180" height="40" rx="8" fill="#FFFFFF" stroke="#DCE6E4" stroke-width="2"/>
  <text x="150" y="96" text-anchor="middle" fill="#253238" font-size="18" font-weight="600">タウン駅</text>
  <rect x="330" y="70" width="160" height="40" rx="8" fill="#FFFFFF" stroke="#DCE6E4" stroke-width="2"/>
  <text x="410" y="96" text-anchor="middle" fill="#253238" font-size="18" font-weight="600">耐雨機</text>
  <rect x="90" y="128" width="170" height="40" rx="8" fill="#FFFFFF" stroke="#DCE6E4" stroke-width="2"/>
  <text x="175" y="154" text-anchor="middle" fill="#253238" font-size="18" font-weight="600">タオル液</text>
  <rect x="360" y="128" width="150" height="40" rx="8" fill="#E6F7F5" stroke="#00B4A0" stroke-width="2"/>
  <text x="435" y="154" text-anchor="middle" fill="#00796B" font-size="18" font-weight="600">田植機</text>
  <rect x="180" y="210" width="240" height="44" rx="10" fill="#16212E"/>
  <text x="300" y="238" text-anchor="middle" fill="#FFFFFF" font-size="18" font-weight="700">検索: 田植機</text>
  <line x1="300" y1="200" x2="420" y2="150" stroke="#5C7079" stroke-width="2" marker-end="url(#p18a)"/>
  <text x="300" y="300" text-anchor="middle" fill="#C8553D" font-size="19" font-weight="700">✗ 散らばって引けない</text>
  <text x="300" y="328" text-anchor="middle" fill="#5C7079" font-size="15">1 件しか拾えない</text>
  <rect x="660" y="70" width="160" height="40" rx="8" fill="#E6F7F5" stroke="#00B4A0" stroke-width="2"/>
  <text x="740" y="96" text-anchor="middle" fill="#00796B" font-size="18" font-weight="600">田植機</text>
  <rect x="850" y="70" width="160" height="40" rx="8" fill="#E6F7F5" stroke="#00B4A0" stroke-width="2"/>
  <text x="930" y="96" text-anchor="middle" fill="#00796B" font-size="18" font-weight="600">田植機</text>
  <rect x="660" y="128" width="160" height="40" rx="8" fill="#E6F7F5" stroke="#00B4A0" stroke-width="2"/>
  <text x="740" y="154" text-anchor="middle" fill="#00796B" font-size="18" font-weight="600">田植機</text>
  <rect x="850" y="128" width="160" height="40" rx="8" fill="#E6F7F5" stroke="#00B4A0" stroke-width="2"/>
  <text x="930" y="154" text-anchor="middle" fill="#00796B" font-size="18" font-weight="600">田植機</text>
  <rect x="770" y="210" width="240" height="44" rx="10" fill="#00B4A0"/>
  <text x="890" y="238" text-anchor="middle" fill="#FFFFFF" font-size="18" font-weight="700">検索: 田植機</text>
  <line x1="890" y1="200" x2="890" y2="160" stroke="#5C7079" stroke-width="2" marker-end="url(#p18a)"/>
  <text x="890" y="300" text-anchor="middle" fill="#00796B" font-size="19" font-weight="800">✓ 30+ 件ヒット</text>
  <text x="890" y="328" text-anchor="middle" fill="#5C7079" font-size="15">snippet ハイライト付き</text>
</svg>
</figure>

vocabulary なしだと「タウン駅」「耐雨機」「タオル液」等で散らばって、
**検索しても引けない**。

---
## Step 4: 自動学習サイクル

<figure style="margin:0">
<svg viewBox="0 0 1180 300" role="img" aria-label="誤転写→人が修正→履歴記録→自動発見→vocabulary 追加→次回から自動正規化、を繰り返す学習サイクル" style="width:100%;height:auto;font-family:'Inter','Noto Sans JP',sans-serif">
  <defs><marker id="p19a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#5C7079"/></marker></defs>
  <rect x="15" y="40" width="174" height="140" rx="10" fill="#FFFFFF" stroke="#DCE6E4" stroke-width="2"/>
  <circle cx="102" cy="80" r="19" fill="#00B4A0"/>
  <text x="102" y="87" text-anchor="middle" fill="#FFFFFF" font-size="20" font-weight="800">1</text>
  <text x="102" y="134" text-anchor="middle" fill="#16212E" font-size="16" font-weight="700">新しい誤転写</text>
  <text x="102" y="158" text-anchor="middle" fill="#5C7079" font-size="13">「タウン液」</text>
  <rect x="207" y="40" width="174" height="140" rx="10" fill="#FFFFFF" stroke="#DCE6E4" stroke-width="2"/>
  <circle cx="294" cy="80" r="19" fill="#00B4A0"/>
  <text x="294" y="87" text-anchor="middle" fill="#FFFFFF" font-size="20" font-weight="800">2</text>
  <text x="294" y="134" text-anchor="middle" fill="#16212E" font-size="16" font-weight="700">人が手動で修正</text>
  <text x="294" y="158" text-anchor="middle" fill="#5C7079" font-size="13">→「田植機」</text>
  <rect x="399" y="40" width="174" height="140" rx="10" fill="#FFFFFF" stroke="#DCE6E4" stroke-width="2"/>
  <circle cx="486" cy="80" r="19" fill="#00B4A0"/>
  <text x="486" y="87" text-anchor="middle" fill="#FFFFFF" font-size="20" font-weight="800">3</text>
  <text x="486" y="134" text-anchor="middle" fill="#16212E" font-size="16" font-weight="700">編集履歴を記録</text>
  <text x="486" y="158" text-anchor="middle" fill="#5C7079" font-size="13">voice_transcriptions</text>
  <rect x="591" y="40" width="174" height="140" rx="10" fill="#FFFFFF" stroke="#DCE6E4" stroke-width="2"/>
  <circle cx="678" cy="80" r="19" fill="#00B4A0"/>
  <text x="678" y="87" text-anchor="middle" fill="#FFFFFF" font-size="20" font-weight="800">4</text>
  <text x="678" y="134" text-anchor="middle" fill="#16212E" font-size="16" font-weight="700">自動で発見</text>
  <text x="678" y="158" text-anchor="middle" fill="#5C7079" font-size="13">mining（by-term）</text>
  <rect x="783" y="40" width="174" height="140" rx="10" fill="#FFFFFF" stroke="#DCE6E4" stroke-width="2"/>
  <circle cx="870" cy="80" r="19" fill="#00B4A0"/>
  <text x="870" y="87" text-anchor="middle" fill="#FFFFFF" font-size="20" font-weight="800">5</text>
  <text x="870" y="134" text-anchor="middle" fill="#16212E" font-size="16" font-weight="700">vocabulary に追加</text>
  <rect x="975" y="40" width="174" height="140" rx="10" fill="#FFFFFF" stroke="#DCE6E4" stroke-width="2"/>
  <circle cx="1062" cy="80" r="19" fill="#00B4A0"/>
  <text x="1062" y="87" text-anchor="middle" fill="#FFFFFF" font-size="20" font-weight="800">6</text>
  <text x="1062" y="134" text-anchor="middle" fill="#16212E" font-size="16" font-weight="700">次回から自動正規化</text>
  <line x1="189" y1="110" x2="207" y2="110" stroke="#5C7079" stroke-width="2" marker-end="url(#p19a)"/>
  <line x1="381" y1="110" x2="399" y2="110" stroke="#5C7079" stroke-width="2" marker-end="url(#p19a)"/>
  <line x1="573" y1="110" x2="591" y2="110" stroke="#5C7079" stroke-width="2" marker-end="url(#p19a)"/>
  <line x1="765" y1="110" x2="783" y2="110" stroke="#5C7079" stroke-width="2" marker-end="url(#p19a)"/>
  <line x1="957" y1="110" x2="975" y2="110" stroke="#5C7079" stroke-width="2" marker-end="url(#p19a)"/>
  <path d="M1062,180 L1062,250 L102,250 L102,180" fill="none" stroke="#00B4A0" stroke-width="2.4" marker-end="url(#p19a)"/>
  <text x="582" y="242" text-anchor="middle" fill="#00796B" font-size="16" font-weight="700">くり返すたびに賢くなる</text>
</svg>
</figure>

→ **編集 = 訓練データ、organization が messenger を育てる**

---
## Step 5: 続けていくと（見込み）

- 続ければ vocabulary・guidelines は増えていく想定
- 組織の独自語彙が **辞書として永続化**
- 蓄積が進むほど、**先輩の語彙を引き継ぎやすくなる**
- 「**人と AI の混合チーム OS**」の core

---
<!-- _class: section -->

# 4. アーキテクチャ

---
## システム構成

<figure style="margin:0">
<svg viewBox="0 0 1180 460" role="img" aria-label="PWA から Nginx 経由で Node.js サーバへ。Node は PostgreSQL・Redis・OpenAI・Aivis を利用し、Light/Deep エージェントは tealus-mcp 経由で MCP 接続する構成図" style="width:100%;height:auto;font-family:'Inter','Noto Sans JP',sans-serif">
  <defs><marker id="ah" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#5C7079"/></marker></defs>
  <text x="24" y="65" transform="rotate(-90 24 65)" text-anchor="middle" fill="#00796B" font-size="15" font-weight="700">① アプリ層</text>
  <text x="24" y="215" transform="rotate(-90 24 215)" text-anchor="middle" fill="#00796B" font-size="15" font-weight="700">② データ / AI</text>
  <text x="24" y="385" transform="rotate(-90 24 385)" text-anchor="middle" fill="#00796B" font-size="15" font-weight="700">③ エージェント</text>
  <rect x="80" y="30" width="210" height="70" rx="10" fill="#FFFFFF" stroke="#DCE6E4" stroke-width="2"/>
  <text x="185" y="62" text-anchor="middle" fill="#16212E" font-size="22" font-weight="700">PWA</text>
  <text x="185" y="85" text-anchor="middle" fill="#5C7079" font-size="15">React</text>
  <rect x="420" y="30" width="160" height="70" rx="10" fill="#FFFFFF" stroke="#DCE6E4" stroke-width="2"/>
  <text x="500" y="72" text-anchor="middle" fill="#16212E" font-size="22" font-weight="700">Nginx</text>
  <rect x="720" y="30" width="360" height="70" rx="10" fill="#E6F7F5" stroke="#00B4A0" stroke-width="2.5"/>
  <text x="900" y="62" text-anchor="middle" fill="#16212E" font-size="22" font-weight="800">Node.js</text>
  <text x="900" y="85" text-anchor="middle" fill="#5C7079" font-size="15">Express + Socket.IO</text>
  <line x1="290" y1="65" x2="414" y2="65" stroke="#5C7079" stroke-width="2" marker-end="url(#ah)"/>
  <text x="352" y="56" text-anchor="middle" fill="#5C7079" font-size="14">HTTPS / WS</text>
  <line x1="580" y1="65" x2="714" y2="65" stroke="#5C7079" stroke-width="2" marker-end="url(#ah)"/>
  <text x="647" y="56" text-anchor="middle" fill="#5C7079" font-size="14">proxy</text>
  <line x1="900" y1="100" x2="900" y2="138" stroke="#5C7079" stroke-width="2"/>
  <line x1="185" y1="138" x2="905" y2="138" stroke="#5C7079" stroke-width="2"/>
  <line x1="185" y1="138" x2="185" y2="173" stroke="#5C7079" stroke-width="2" marker-end="url(#ah)"/>
  <line x1="405" y1="138" x2="405" y2="173" stroke="#5C7079" stroke-width="2" marker-end="url(#ah)"/>
  <line x1="645" y1="138" x2="645" y2="173" stroke="#5C7079" stroke-width="2" marker-end="url(#ah)"/>
  <line x1="905" y1="138" x2="905" y2="173" stroke="#5C7079" stroke-width="2" marker-end="url(#ah)"/>
  <rect x="90" y="175" width="190" height="80" rx="10" fill="#FFFFFF" stroke="#DCE6E4" stroke-width="2"/>
  <text x="185" y="213" text-anchor="middle" fill="#16212E" font-size="20" font-weight="700">PostgreSQL</text>
  <text x="185" y="237" text-anchor="middle" fill="#5C7079" font-size="14">メッセージ / 履歴</text>
  <rect x="330" y="175" width="150" height="80" rx="10" fill="#FFFFFF" stroke="#DCE6E4" stroke-width="2"/>
  <text x="405" y="213" text-anchor="middle" fill="#16212E" font-size="20" font-weight="700">Redis</text>
  <text x="405" y="237" text-anchor="middle" fill="#5C7079" font-size="14">pub/sub・cache</text>
  <rect x="520" y="175" width="250" height="80" rx="10" fill="#FFFFFF" stroke="#DCE6E4" stroke-width="2"/>
  <text x="645" y="209" text-anchor="middle" fill="#16212E" font-size="20" font-weight="700">OpenAI API</text>
  <text x="645" y="235" text-anchor="middle" fill="#5C7079" font-size="14">Whisper / gpt-4o-mini</text>
  <rect x="820" y="175" width="170" height="80" rx="10" fill="#FFFFFF" stroke="#DCE6E4" stroke-width="2"/>
  <text x="905" y="213" text-anchor="middle" fill="#16212E" font-size="20" font-weight="700">Aivis</text>
  <text x="905" y="237" text-anchor="middle" fill="#5C7079" font-size="14">TTS（音声合成）</text>
  <rect x="120" y="345" width="240" height="80" rx="10" fill="#FFFFFF" stroke="#DCE6E4" stroke-width="2"/>
  <text x="240" y="383" text-anchor="middle" fill="#16212E" font-size="20" font-weight="700">Light Agent</text>
  <text x="240" y="407" text-anchor="middle" fill="#5C7079" font-size="14">agent-server</text>
  <rect x="430" y="345" width="230" height="80" rx="10" fill="#FFFFFF" stroke="#DCE6E4" stroke-width="2"/>
  <text x="545" y="383" text-anchor="middle" fill="#16212E" font-size="20" font-weight="700">Deep Agent</text>
  <text x="545" y="407" text-anchor="middle" fill="#5C7079" font-size="14">Claude Code</text>
  <rect x="720" y="345" width="250" height="80" rx="10" fill="#E6F7F5" stroke="#00B4A0" stroke-width="2.5"/>
  <text x="845" y="383" text-anchor="middle" fill="#16212E" font-size="20" font-weight="800">tealus-mcp</text>
  <text x="845" y="407" text-anchor="middle" fill="#5C7079" font-size="14">22 MCP tools</text>
  <line x1="360" y1="385" x2="714" y2="385" stroke="#5C7079" stroke-width="2" marker-end="url(#ah)"/>
  <line x1="660" y1="385" x2="714" y2="385" stroke="#5C7079" stroke-width="2" marker-end="url(#ah)"/>
  <path d="M845,345 L845,322 L1120,322 L1120,90 L1082,90" fill="none" stroke="#00B4A0" stroke-width="2.2" marker-end="url(#ah)"/>
  <text x="982" y="314" text-anchor="middle" fill="#00796B" font-size="14" font-weight="700">MCP（22 tools）</text>
</svg>
</figure>

**標準 web stack に AI / MCP を統合した clean な構成**

---
## 技術 stack — よく使う技術だけ

| 層 | 技術 |
|---|---|
| Frontend | **React + Vite**、PWA、Service Worker |
| Backend | **Node.js (Express + Socket.IO)** |
| Database | **PostgreSQL** (RLS で行単位制御) |
| Cache | **Redis** (WebSocket Pub/Sub、在席状態) |
| AI | **OpenAI API** + Claude Code + MCP |
| Deploy | **Docker** (NAS / Linux / Mac) |
| 通話 (任意) | **mediasoup SFU** |

→ **OSS 採用者が手元で動かしやすい、自社改造もしやすい**

---
## Docker 構成 (3 種)

| compose | 起動内容 | 用途 |
|---|---|---|
| `docker-compose.yml` | Postgres + Redis のみ | 開発者環境 |
| **`docker-compose.full.yml`** | + Node サービス全部 | **NAS / 本番採用者** |
| `docker-compose.rtc.yml` | + rtc-server (mediasoup) | 通話まで含む完全構成 |

**1 ファイル paste & build** で立ち上がる（Synology / QNAP / UGREEN で確認）

---
## MCP エコシステム (22 ツール)

<figure style="margin:0">
<svg viewBox="0 0 1180 384" role="img" aria-label="MCP 22 ツールを 送る6・読む5・文字化1・部屋4・タスク3・タグ既読3 の6カテゴリに分類" style="width:100%;height:auto;font-family:'Inter','Noto Sans JP',sans-serif">
  <rect x="10" y="8" width="372" height="176" rx="10" fill="#FFFFFF" stroke="#DCE6E4" stroke-width="2"/>
  <text x="28" y="40" fill="#00796B" font-size="19" font-weight="800">送る</text>
  <rect x="324" y="21" width="42" height="25" rx="12" fill="#E6F7F5"/>
  <text x="345" y="39" text-anchor="middle" fill="#00796B" font-size="15" font-weight="700">6</text>
  <text x="28" y="68" fill="#253238" font-size="14" font-family="'JetBrains Mono','Noto Sans JP',monospace">send_message</text>
  <text x="28" y="88" fill="#253238" font-size="14" font-family="'JetBrains Mono','Noto Sans JP',monospace">send_image</text>
  <text x="28" y="108" fill="#253238" font-size="14" font-family="'JetBrains Mono','Noto Sans JP',monospace">send_form</text>
  <text x="28" y="128" fill="#253238" font-size="14" font-family="'JetBrains Mono','Noto Sans JP',monospace">send_text_as_file</text>
  <text x="28" y="148" fill="#253238" font-size="14" font-family="'JetBrains Mono','Noto Sans JP',monospace">edit_message</text>
  <text x="28" y="168" fill="#253238" font-size="14" font-family="'JetBrains Mono','Noto Sans JP',monospace">generate_and_send_image</text>
  <rect x="399" y="8" width="372" height="176" rx="10" fill="#FFFFFF" stroke="#DCE6E4" stroke-width="2"/>
  <text x="417" y="40" fill="#00796B" font-size="19" font-weight="800">読む</text>
  <rect x="713" y="21" width="42" height="25" rx="12" fill="#E6F7F5"/>
  <text x="734" y="39" text-anchor="middle" fill="#00796B" font-size="15" font-weight="700">5</text>
  <text x="417" y="68" fill="#253238" font-size="14" font-family="'JetBrains Mono','Noto Sans JP',monospace">get_messages</text>
  <text x="417" y="88" fill="#253238" font-size="14" font-family="'JetBrains Mono','Noto Sans JP',monospace">search_messages</text>
  <text x="417" y="108" fill="#253238" font-size="14" font-family="'JetBrains Mono','Noto Sans JP',monospace">read_document</text>
  <text x="417" y="128" fill="#253238" font-size="14" font-family="'JetBrains Mono','Noto Sans JP',monospace">get_message_media</text>
  <text x="417" y="148" fill="#253238" font-size="14" font-family="'JetBrains Mono','Noto Sans JP',monospace">get_message_edit_history</text>
  <rect x="788" y="8" width="372" height="176" rx="10" fill="#FFFFFF" stroke="#DCE6E4" stroke-width="2"/>
  <text x="806" y="40" fill="#00796B" font-size="19" font-weight="800">文字化</text>
  <rect x="1102" y="21" width="42" height="25" rx="12" fill="#E6F7F5"/>
  <text x="1123" y="39" text-anchor="middle" fill="#00796B" font-size="15" font-weight="700">1</text>
  <text x="806" y="68" fill="#253238" font-size="14" font-family="'JetBrains Mono','Noto Sans JP',monospace">transcribe_media</text>
  <rect x="10" y="200" width="372" height="176" rx="10" fill="#FFFFFF" stroke="#DCE6E4" stroke-width="2"/>
  <text x="28" y="232" fill="#00796B" font-size="19" font-weight="800">部屋</text>
  <rect x="324" y="213" width="42" height="25" rx="12" fill="#E6F7F5"/>
  <text x="345" y="231" text-anchor="middle" fill="#00796B" font-size="15" font-weight="700">4</text>
  <text x="28" y="260" fill="#253238" font-size="14" font-family="'JetBrains Mono','Noto Sans JP',monospace">list_rooms</text>
  <text x="28" y="280" fill="#253238" font-size="14" font-family="'JetBrains Mono','Noto Sans JP',monospace">join_room</text>
  <text x="28" y="300" fill="#253238" font-size="14" font-family="'JetBrains Mono','Noto Sans JP',monospace">create_room</text>
  <text x="28" y="320" fill="#253238" font-size="14" font-family="'JetBrains Mono','Noto Sans JP',monospace">delete_room</text>
  <rect x="399" y="200" width="372" height="176" rx="10" fill="#FFFFFF" stroke="#DCE6E4" stroke-width="2"/>
  <text x="417" y="232" fill="#00796B" font-size="19" font-weight="800">タスク</text>
  <rect x="713" y="213" width="42" height="25" rx="12" fill="#E6F7F5"/>
  <text x="734" y="231" text-anchor="middle" fill="#00796B" font-size="15" font-weight="700">3</text>
  <text x="417" y="260" fill="#253238" font-size="14" font-family="'JetBrains Mono','Noto Sans JP',monospace">list_tasks</text>
  <text x="417" y="280" fill="#253238" font-size="14" font-family="'JetBrains Mono','Noto Sans JP',monospace">add_task</text>
  <text x="417" y="300" fill="#253238" font-size="14" font-family="'JetBrains Mono','Noto Sans JP',monospace">update_task</text>
  <rect x="788" y="200" width="372" height="176" rx="10" fill="#FFFFFF" stroke="#DCE6E4" stroke-width="2"/>
  <text x="806" y="232" fill="#00796B" font-size="19" font-weight="800">タグ・既読</text>
  <rect x="1102" y="213" width="42" height="25" rx="12" fill="#E6F7F5"/>
  <text x="1123" y="231" text-anchor="middle" fill="#00796B" font-size="15" font-weight="700">3</text>
  <text x="806" y="260" fill="#253238" font-size="14" font-family="'JetBrains Mono','Noto Sans JP',monospace">list_tags</text>
  <text x="806" y="280" fill="#253238" font-size="14" font-family="'JetBrains Mono','Noto Sans JP',monospace">mark_tag_done</text>
  <text x="806" y="300" fill="#253238" font-size="14" font-family="'JetBrains Mono','Noto Sans JP',monospace">mark_read</text>
</svg>
</figure>

**`npx -y github:gamasenninn/tealus-mcp`** 1 行で導入。
Light/Deep agent 両対応。

---
<!-- _class: section -->

# 5. 競合比較

---
<!-- _class: compare -->

## 何が、同時に手に入るか

| 観点 | LINE WORKS | Slack / Teams | Discord | Mattermost | **Tealus** |
|---|:---:|:---:|:---:|:---:|:---:|
| 自社運用 | ❌ | △ (Enterprise) | ❌ | ✅ | **✅** |
| AI ネイティブ設計 | △ | △ (後付け) | ❌ | △ | **✅** |
| AI と人の対等性 | ❌ | ❌ | ❌ | ❌ | **✅** |
| 使うほど賢くなる | ❌ | ❌ | ❌ | ❌ | **✅** |
| 業務無線統合 | △ | △ | ❌ | ❌ | **✅** |
| OSS | ❌ | ❌ | ❌ | ✅ | **✅** |
| 商用サポート・SLA | ✅ | ✅ | ❌ | △ | **❌** |

*2026-11・当方調べ。各製品の標準機能で比較（△ = 追加契約・プラグインで可）*

→ **自社運用・AI・無線は Tealus で 1 つに。サポートやアプリはこれから**

---
## 採用判断軸別の優位性

### Mattermost を検討した人へ
- 自社運用 OSS なら Mattermost と並列 → **AI ネイティブ + Self-improving** が Tealus 優位

### Slack の AI 機能を検討した人へ
- AI 後付けで満足するなら Slack でも → **データ主権 + 自社運用** が Tealus 優位

### LINE / LINE WORKS で困っている人へ
- 業務効率化したいなら → **データ主権・AI・無線**の軸で Tealus 優位

---
<!-- _class: section -->

# 6. 採用方法とコスト

---
## 導入手順 (~30 分)

```bash
# 1. clone
git clone https://github.com/gamasenninn/tealus

# 2. .env 設定 (PostgreSQL / Redis / OpenAI API key)
cp server/.env.example server/.env
vim server/.env

# 3. NAS / Linux / Mac で立ち上げ
docker-compose -f docker-compose.full.yml up -d

# 4. Claude Code から MCP 統合
npx -y github:gamasenninn/tealus-mcp

# 完了
```

---
## 必要環境

| 項目 | 最低 | 推奨 |
|---|---|---|
| OS | Linux / Mac mini / NAS | NAS (Synology / QNAP / UGREEN) |
| メモリ | **4 GB** | **8 GB+** |
| ディスク | **50 GB** | **1 TB+** (50 ユーザ × 3 年メディア蓄積想定) |
| ネット | 100 Mbps | 1 Gbps |
| API key | OpenAI (任意) | OpenAI + Aivis (TTS) |

---
## コスト感 (SMB 規模、月額)

| 項目 | コスト |
|---|---|
| NAS 電気代 | ~500 円 |
| OpenAI API (Whisper + gpt-4o-mini) | ~1,000-2,000 円 |
| Aivis (任意、TTS) | ~500-1,000 円 |
| **合計** | **~1,500-3,500 円/月** |

vs Slack 有料プラン: **1,000 円/user × 10 user = 月 10,000 円**

→ **10 人なら、月額はおよそ 1/3〜1/6**（NAS 本体・運用の手間・Claude Code を使う場合の利用料は別）

---
## tealus-mcp 統合例 (Claude Code)

```json
{
  "mcpServers": {
    "tealus": {
      "command": "npx",
      "args": ["-y", "github:gamasenninn/tealus-mcp"],
      "env": {
        "TEALUS_API_URL": "https://your-tealus.example.com",
        "TEALUS_USER_ID": "AI_BOT",
        "TEALUS_PASSWORD": "..."
      }
    }
  }
}
```

→ **Claude Code が Tealus の 22 ツールをすべて使える**

---
<!-- _class: section -->

# 7. Roadmap

---
## 現状 (v0.13.0、active development)

- ✅ Phase 1-4 完了 (messenger 基本 + AI + 通話)
- ✅ MCP 22 ツール
- ✅ self-improving サイクル実機実証
- ✅ Docker 化（NAS デプロイ可能）
- 🔄 継続リリース中（最新 **v0.13.0**）

---
## これからの方向性（最新は GitHub のロードマップで）

- ✅ ここまで: NAS デプロイ・AI 標準搭載・通話・タスク一覧（v0.13.0 まで）
- 🔜 これから: 通知と運用まわりの改善を継続
- 詳しい計画と進捗は GitHub の Issues / ロードマップで公開

---
## 長期 (Phase 5、vision)

- 🌱 **感謝経済** (Phase 5、ブロックチェーン token)
- 🌱 NAS クラスター構成、Tealus 同士の緩い連携
- 🌱 ゲストルーム / 外部チャット連携
- 🌱 思想書としてのドキュメント (技術ではなく価値観)

---
<!-- _class: section -->

# 8. 数字と透明性

---
<!-- _class: stat -->

## 数字 (2026-11 時点)

| 指標 | 数 |
|---|---:|
| MCP tools | **22** |
| 自動テスト (CI) | **10,000+ ケース** |
| GitHub issues | **660+** |
| commit (累積) | **1,700+** |

→ **経過はすべて公開リポジトリで確認できます**

---
## 透明性

- ✅ **GitHub Issue tracker**: 設計の議論から変更まで公開
- ✅ **設計書**: 要件定義 / DB 設計 / アーキテクチャ
- ✅ **CHANGELOG**: Keep a Changelog 形式
- ✅ **公式 docs**: https://docs.tealus.dev (mkdocs --strict ゼロ警告)

→ **主な設計判断・変更履歴は GitHub で追える**。OSS としての信用設計

---
## 開発当事者 = AI + 人

- 開発は 1 人 (gamasenninn) + 複数 AI session の混合チーム
- 複数の AI セッションが、専用の連絡ルームで役割分担
- 引き継ぎメモを残し、少しずつ情報の偏りを無くしていく

→ **開発者 1 人と複数の AI セッションが、Tealus の中で連絡しながら作っている**

---
<!-- _class: section -->

# 9. コミュニティ / 採用候補者へ

---
## こんな方に

- **個人開発者**: 自分の社内 messenger を持ちたい、AI で遊びたい
- **SMB の技術者**: コスト削減 + AI 活用 + データ主権
- **研究者**: AI と人の協業の実例として
- **思想共感者**: Teal 組織、Reinventing Organizations 派
- **農業 / 業務無線使用業界**: 業務無線 → AI 連携を体験したい

---
## 向かないケース（正直に）

- **すぐ使える SaaS が欲しい**: 自社で Docker を動かせる人が要ります
- **SLA・手厚いサポートが要る**: 開発は少人数、保証はありません
- **ネイティブアプリ必須**: PWA（ホーム画面追加・通知は可、ストア配布アプリは無し）
- **SSO・監査・大規模運用**: これからの領域で、未検証です
- **データを一切外に出せない**: 文字起こし・整形は OpenAI API を使います（無効化可・機能は減ります）

→ **強く当てはまるなら、いまは見送りを。逆に、Docker を触れる人が 1 人いる小さなチームには合います**

---
## Contribution 歓迎

- 🐛 Bug report / Feature request → GitHub Issues
- 📝 Documentation 改善 → tealus-docs repo
- 💻 Code contribution → PR (CONTRIBUTING.md 参照)
- 🌍 翻訳 (英語化) → tealus-docs i18n
- 🧪 実環境テスト + フィードバック → 業務メモ or Issue

---
## License

- 本体 (`tealus`): **MIT**
- tealus-mcp (`tealus-mcp`): **MIT**
- 公式 docs (`tealus-docs`): **MIT**

→ **商用利用可、改変可、再配布可。義務は著作権表示とライセンス文の同梱**

---
<!-- _class: section -->

# 10. Closing

---
<!-- _class: claim -->

## 一行で

> # 人と AI が同じテーブルで働く社内 messenger

### Tealus は、

- ✅ **自社で動く** (NAS / Linux / Mac、Docker 1 コマンド)
- ✅ **AI ネイティブ** (MCP 22 ツール、Light/Deep agent)
- ✅ **使うほど賢くなる** (編集 → 自動学習)
- ✅ **OSS** (MIT、自分達でいじれる)

---
<!-- _class: cta dark -->

## Try it

```bash
git clone https://github.com/gamasenninn/tealus
cd tealus
cp server/.env.example server/.env   # OpenAI key を設定
docker-compose -f docker-compose.full.yml up -d
```

- ⭐ Star: https://github.com/gamasenninn/tealus
- 📚 Docs: https://docs.tealus.dev
- 🐛 Issues: https://github.com/gamasenninn/tealus/issues

---
<!-- _class: plain -->

## Q&A

---
<!--
[Q&A Talking Points]
- 録音の質、エコー対策 → Whisper、CLI --watch VOX
- vocabulary を 37 件まで育てるのに 1 ヶ月? → 数日で頻出語彙、残りは mining
- privacy → self-hosted、OpenAI 設定で OFF 可
- OpenAI 依存代替 → local Whisper / Ollama roadmap
- 他 messenger 連携 → LINE 連携 #160
- コスト → 1500-3500 円/月 (SMB 規模)
- 導入時間 → ~30 分

[Demo Q&A 候補は demo-scenarios.md 参照]
-->

<!-- _class: plain -->

# Thank you

---
<!-- _class: colophon -->

## 改訂履歴

- 2026-11-29 v2: v0.13.0 に合わせて数字・比較表・表現を更新、「向かないケース」を追加、全 52 枚（LP班・音声作り直し）。
- 2026-04-30 v1: OSS 採用検討者向け Full pitch 初版。約 45 slides、本編 35 分 + Q&A 10 分想定。Phase 0 共通素材 (philosophy / numbers / architecture / demo) を引用しつつ、audience 固有の採用判断軸 / コスト / 競合比較 / Roadmap で構成。Marp 形式 (`---` slide 区切り)。
