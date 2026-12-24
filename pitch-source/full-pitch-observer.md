---
marp: true
theme: tealus
paginate: true
header: 'Tealus Observer — 遠くのマシンと IoT を見張る'
footer: '2026 / Tealus Observer（開発中）'
---

<!-- _class: cover -->

# Tealus Observer

## 遠くのマシンと IoT を、外に穴を開けずに見張る

### 既存の MQTT の機器を、人と AI の同じテーブルへ — 開発者向けに、仕組みまで

---

## 課題 — 状態は知りたい。でも外から入る穴は増やしたくない

社外の PC、倉庫のセンサー、お客様先の機器。「生きているか・異常はないか」を知りたい場面は多いです。

- でも監視のために、外から入る口（ポート開け・VPN・新しい受け口）は増やしたくない
- 既存の IoT は MQTT で喋るが、MQTT をそのまま社外にさらすのは危ない
- 届いた値は、人が見るだけでなく、**AI にも渡して気づき・対応につなげたい**
- 全部オンプレで、標準の部品で組みたい

**「外から入れない」を守ったまま、遠くの機械を同じテーブルに載せたい。**

---

## 考え方 — 上りだけ・Tealus は素通し・判定と鍵は分離

<div style="display:flex;gap:40px;margin-top:6px">
<div style="flex:1;min-width:0">

**つなぎ方は 2 つ**
- 社内の機器・PC は、MQTT ブローカーに**投げるだけ**（LAN の中・直）
- 遠くの機械は、**HTTPS で外へ出るだけ**。既存の Tealus 公開名を通る

</div>
<div style="flex:1;min-width:0">

**役割をはっきり分ける**
- Tealus 本体は**中継だけ**。中身を読まず・DB に書かず・ブローカーの鍵も持たない
- 鍵の確認・話題の決定・MQTT は、**分離した中継役**が持つ

</div>
</div>

**新しいポートは増やさない。Tealus は通すだけ。重たい判断は外の部品が持つ。**

---

## 全体の形 — 2 つの道が、1 つのブローカーへ

<div style="text-align:center;margin-top:4px">
<svg viewBox="0 0 1180 470" role="img" aria-label="社内の機器は MQTT 直でブローカーへ、遠隔の機械は HTTPS で Tealus の中継と中継役を通ってブローカーへ。ブローカーから collector が記録と判定をし、時系列DBとGrafana、条件を満たした知らせがTealusの部屋で人とAIへ" style="width:100%;max-width:1180px;height:auto;font-family:'Noto Sans JP',sans-serif">
  <defs>
    <marker id="ar" markerWidth="9" markerHeight="9" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 Z" fill="#5C7079"/></marker>
  </defs>
  <!-- inputs -->
  <rect x="24" y="70" width="188" height="66" rx="12" fill="#E6F7F5" stroke="#00796B" stroke-width="2.5"/>
  <text x="118" y="98" text-anchor="middle" fill="#00796B" font-size="15" font-weight="800">社内の機器・PC</text>
  <text x="118" y="119" text-anchor="middle" fill="#5C7079" font-size="12">LAN の中</text>
  <rect x="24" y="356" width="188" height="66" rx="12" fill="#F3FBFA" stroke="#00B4A0" stroke-width="2.5"/>
  <text x="118" y="384" text-anchor="middle" fill="#00796B" font-size="15" font-weight="800">遠隔の機械</text>
  <text x="118" y="405" text-anchor="middle" fill="#5C7079" font-size="12">社外（NAT の内側でも）</text>
  <!-- remote path boxes -->
  <rect x="252" y="356" width="196" height="66" rx="12" fill="#FFFFFF" stroke="#CFD8DC" stroke-width="2"/>
  <text x="350" y="382" text-anchor="middle" fill="#2C3E44" font-size="13.5" font-weight="700">Tealus 本体</text>
  <text x="350" y="403" text-anchor="middle" fill="#5C7079" font-size="12">/relay-api・中継だけ</text>
  <rect x="488" y="356" width="200" height="66" rx="12" fill="#FFFFFF" stroke="#CFD8DC" stroke-width="2"/>
  <text x="588" y="382" text-anchor="middle" fill="#2C3E44" font-size="13.5" font-weight="700">中継役</text>
  <text x="588" y="403" text-anchor="middle" fill="#5C7079" font-size="12">鍵確認・HTTP→MQTT</text>
  <!-- broker -->
  <rect x="470" y="150" width="218" height="82" rx="14" fill="#00B4A0" stroke="#00796B" stroke-width="2.5"/>
  <text x="579" y="182" text-anchor="middle" fill="#FFFFFF" font-size="16" font-weight="800">MQTT ブローカー</text>
  <text x="579" y="205" text-anchor="middle" fill="#E6F7F5" font-size="12">mosquitto・TLS・LAN 内</text>
  <!-- collector -->
  <rect x="736" y="152" width="132" height="78" rx="12" fill="#E6F7F5" stroke="#00796B" stroke-width="2.5"/>
  <text x="802" y="186" text-anchor="middle" fill="#00796B" font-size="14" font-weight="800">collector</text>
  <text x="802" y="206" text-anchor="middle" fill="#5C7079" font-size="11.5">記録・判定</text>
  <!-- outputs -->
  <rect x="916" y="60" width="240" height="70" rx="12" fill="#FFFFFF" stroke="#CFD8DC" stroke-width="2"/>
  <text x="1036" y="88" text-anchor="middle" fill="#2C3E44" font-size="14" font-weight="700">時系列 DB ＋ Grafana</text>
  <text x="1036" y="110" text-anchor="middle" fill="#5C7079" font-size="12">推移を見る</text>
  <rect x="916" y="168" width="150" height="62" rx="12" fill="#FFFFFF" stroke="#CFD8DC" stroke-width="2"/>
  <text x="991" y="196" text-anchor="middle" fill="#2C3E44" font-size="13.5" font-weight="700">知らせ</text>
  <text x="991" y="216" text-anchor="middle" fill="#5C7079" font-size="11.5">条件を満たしたら</text>
  <rect x="916" y="300" width="240" height="72" rx="12" fill="#E6F7F5" stroke="#00796B" stroke-width="2.5"/>
  <text x="1036" y="329" text-anchor="middle" fill="#00796B" font-size="14.5" font-weight="800">Tealus の部屋</text>
  <text x="1036" y="351" text-anchor="middle" fill="#5C7079" font-size="12">人 ＋ AI（@cc-）</text>
  <!-- arrows -->
  <line x1="212" y1="103" x2="466" y2="180" stroke="#5C7079" stroke-width="2.2" marker-end="url(#ar)"/>
  <text x="300" y="128" fill="#00796B" font-size="12.5" font-weight="700">MQTT 直・TLS</text>
  <line x1="212" y1="389" x2="248" y2="389" stroke="#5C7079" stroke-width="2.2" marker-end="url(#ar)"/>
  <text x="206" y="444" fill="#00796B" font-size="12.5" font-weight="700">HTTPS で外へ出るだけ</text>
  <line x1="448" y1="389" x2="484" y2="389" stroke="#5C7079" stroke-width="2.2" marker-end="url(#ar)"/>
  <text x="452" y="444" fill="#5C7079" font-size="11.5">HTTP（同じ PC）</text>
  <line x1="600" y1="356" x2="588" y2="236" stroke="#5C7079" stroke-width="2.2" marker-end="url(#ar)"/>
  <text x="604" y="300" fill="#5C7079" font-size="11.5">MQTT</text>
  <line x1="688" y1="191" x2="732" y2="191" stroke="#5C7079" stroke-width="2.2" marker-end="url(#ar)"/>
  <line x1="868" y1="172" x2="912" y2="110" stroke="#5C7079" stroke-width="2.2" marker-end="url(#ar)"/>
  <line x1="868" y1="196" x2="912" y2="198" stroke="#5C7079" stroke-width="2.2" marker-end="url(#ar)"/>
  <line x1="991" y1="230" x2="1016" y2="296" stroke="#5C7079" stroke-width="2.2" marker-end="url(#ar)"/>
  <text x="1000" y="268" fill="#00796B" font-size="11.5" font-weight="700">部屋へ</text>
</svg>
</div>

**2 つの道が 1 つのブローカーへ。そこから、見て・知らせる。**

---

## 安全① — 新しい穴を開けない

遠くの機械は **HTTPS で外へ出るだけ**。入口は、いまある Tealus の公開名です。

<div style="display:flex;gap:40px;margin-top:6px">
<div style="flex:1;min-width:0">

**Tealus 本体は中継だけ**
- 中身を読まない・DB に書かない
- ブローカーの鍵は持たない
- 足したのは中継の口 1 つ。本体の変更は小さい

</div>
<div style="flex:1;min-width:0">

**だから**
- 社内に新しい受信口（ポート開け・VPN）を作らない
- NAT の内側の機械も、外へ出るだけでつながる
- 既存の運用・公開名の守りをそのまま使える

</div>
</div>

**監視のために新しいポートは開けません（守るのは、いまある公開名の口 1 つ）。**

---

## 安全② — 最小権限と、分ける

<div style="display:flex;gap:40px;margin-top:6px">
<div style="flex:1;min-width:0">

**分離**
- Observer は Tealus の repo にも本番 DB にも入らない
- 投稿は「機械の口座」から、1 つの部屋だけに

</div>
<div style="flex:1;min-width:0">

**鍵と上限**
- 機械ごとの鍵（中継役は**ハッシュだけ**を持つ）
- ブローカーは**既定で拒否**、機械は自分の話題だけに書ける
- 回数の上限は**鍵を確かめた後だけ**で数える

</div>
</div>

**鍵の無い大量アクセスは、手前（CDN）で止める設計です（回数規則の設定はこれから）。**

---

## 取りこぼさない — 届いたら消す、を端から端まで

- 送り手は**取り置き**（spool）を持つ。送れないときは手元にためて、つながったら古い順に送る
- 中継役は、**ブローカーが受け取ってから** 200 を返す（受け取れなければ 503）
- 「届いたら消す」が端から端までつながるので、途中に預かり表が要らない
- 重なりは「機械・項目・時刻」で落とす
- Tealus が止まっている間の知らせは、見張りが抱えて**戻ったら送り直す**

**短い停止なら取りこぼさない設計です（取り置きには上限があり、長い停止では古い値から捨てます）。**

---

## 標準スタック — 手元の、ふつうの部品

<div style="display:flex;gap:40px;margin-top:6px">
<div style="flex:1;min-width:0">

- **ブローカー**：mosquitto（dynamic-security・TLS）
- **送り手**：MQTT 5（遺言つき・持続セッション）
- **collector**：受けて記録し、条件で判定する

</div>
<div style="flex:1;min-width:0">

- **時系列 DB ＋ Grafana**：推移と一覧を見る
- **知らせ**：条件を満たしたら部屋へ出す
- クラウドの監視サービス不要。PC 1 台の Docker から始められる

</div>
</div>

**特別な SaaS に縛られない。標準の MQTT と Grafana で、手元に全部そろいます。**

---

## 大きな特長 — 既存の IoT を、AI と結びつける

標準の MQTT（TLS・機器ごとの鍵・決まった話題と形）に合わせれば、既存の機器も同じ見張りに載せられる作りです。そして肝心なのはここです。

- 値は Grafana で見られ、**条件を満たした知らせが Tealus の部屋に出る**
- 部屋には人も AI もいる。知らせに `@cc-` を付けて **AI を起こせる作り**（実運用での確認はこれから）
- 「センサーが異常」で終わらず、「何が起きて・どう対応するか」まで同じ場所で進む
- AI はあくまで**人の判断を助ける側**。条件と記録は見張りに残る

**標準の MQTT に合わせれば、既存の IoT を、人と AI が働くテーブルにつなげられる。**

---

## 知らせ — 条件を満たしたら、部屋へ

<div style="display:flex;gap:40px;margin-top:6px">
<div style="flex:1;min-width:0">

**見るもの（例）**
- CPU・GPU 温度・空き容量
- 機械の切断・長い無音（古さ）
- 送り手の時計のずれ

</div>
<div style="flex:1;min-width:0">

**出し方**
- 「続いたとき」だけ知らせる（1 回の値では知らせない）
- 鳴らすかは**部屋の設定しだい**
- 遺言と「古さ」の**二重の備え**で、黙って止まった機械も拾う（MQTT 直の機械。遠隔は「届かない」で気づく）

</div>
</div>

**うるさくせず、でも見落とさない。多重の備えで静かに見張ります。**

---

## 難所を、設計で潰す

遠くの機械を見張るのは、細かな落とし穴の集まりです。ここを設計で畳んでいます。

- 状態の順番は**接続番号**で決める（遅れて届いた古い値で生き返らせない）
- 切れたら**遺言を作り直して**からつなぎ直す
- **時計のずれ**を見分け、未来・過去の値を取り違えない
- 起動直後は**猶予**を置き、復帰直後の誤報を出さない

**これらは机上の案ではなく、段ごとの試験と監査を何周も通して固めた決まりです。**

---

## 送り手エージェント（いまは Windows 用）— 別に Python を入れず、壊れても安全

<div style="display:flex;gap:40px;margin-top:6px">
<div style="flex:1;min-width:0">

- **Python 同梱**。別に Python を入れなくてよい（導入は管理者が権限を設定）
- 測る部分は**プラグイン**（名前と値の JSON を返すだけ）
- 鍵・接続・取り置きは**エージェントだけ**が持つ

</div>
<div style="flex:1;min-width:0">

- **守りの確かめ**：自分のファイルを他人が書き換えられる状態なら、気づいて知らせる
- 証明書の束を同梱し、**TLS の検証を弱めない**（偽のつなぎ先を断る）
- 行き先の付け替え（3xx）には従わない（鍵を他所へ送らない）

</div>
</div>

**標準部品の上で、堅く作ってあります（検証環境で完成・本番の常用はこれから）。**

---

## デモ — 区画の畑（仮想 ESP32 × 30 台）

社内の MQTT に、作り物のセンサーを流して、動く様子を見られるようにしました。

- 区画 A・B・C に 10 台ずつ、**30 台**の仮想 ESP32（本物をつなぐ前の練習台）
- 測るもの：気温・湿度・土の水分・pH・肥料の濃さ・電池・電波の強さ
- **7 日分の過去**を先に入れ（約 211 万行）、動いている間は **60 秒ごと**にリアルタイム送信
- Grafana に「区画の畑」の画面 1 枚（区画の平均・一覧・1 台ずつ）

**標準の MQTT と Grafana で、農業 IoT のダッシュボードが立ちます。**

---

## デモ — わざと混ぜた異常で、知らせを確かめる

本物らしく、いくつかの「困りごと」を仕込んで、知らせと画面の見本にしています。

- 1 台が**過熱**（換気扇の故障・35℃ 超が続く）
- 1 台の**土が乾く**（点滴の詰まり・水分が 20% を割る）
- 1 台が**電池切れへ**（交換の間に電圧が落ちる）
- 1 区画の **pH が週のうちに下がる**／1 台が決まった時間に**黙る**

**異常が「続いたとき」に知らせが出て、画面で裏が取れる。見本がそろいます。**

---

## 使いどころ

<div style="display:flex;gap:40px;margin-top:6px">
<div style="flex:1;min-width:0">

- 社外・出先の PC の生死と具合
- 倉庫・ハウス・現場のセンサー（温度・湿度・水分…）
- Windows の PC・サーバーの空き容量

</div>
<div style="flex:1;min-width:0">

- 既存の MQTT 機器を、標準に合わせて観測に乗せる
- 本物の ESP32 をつなぐ前の練習台
- 知らせを AI と一緒に受け、対応まで同じ部屋で

</div>
</div>

**「遠い・バラバラ・標準 MQTT」の機械を、1 つのテーブルに集められます。**

---

## 正直なところ — いま動くもの／これから

<div style="display:flex;gap:40px;margin-top:6px">
<div style="flex:1;min-width:0">

**いま動いているもの**
- 中継の口（本番で開通）・中継役・ブローカー・collector・Grafana
- 遠隔 1 台で、端から端まで試験（1 台・試験として）
- 農業デモ（検証環境）

</div>
<div style="flex:1;min-width:0">

**これから**
- 本物の ESP32・多数台での運用
- 別マシンからの LAN 直・CDN の回数規則・AI を起こす連携の実運用
- 新しい送り手の本番での常用（本番は従来版が稼働中）
- これは **Tealus を土台に育てている仕組み**で、本体に取り込み済みの正式機能ではありません

</div>
</div>

**動くところまでを正直に。言い切らず、確かめながら進めています。**

---

## まとめ — 遠くの機械を、同じテーブルへ

- 社内は MQTT 直、遠隔は HTTPS で中継経由。**外に新しい穴を開けない**
- Tealus は中継だけ、鍵と判断は分けて、**最小権限**で
- 標準の MQTT と Grafana で、**データと判断は手元に**
- そして、**既存の IoT を、人と AI の同じテーブルに結びつけられる**

**遠くて、バラバラで、標準の機械を — 見て、知らせ、一緒に対応する。**
