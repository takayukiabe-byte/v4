[index.html](https://github.com/user-attachments/files/27942393/index.html)
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>求人作成フォーム v4</title>
<style>
:root {
  --bg: #f5f7fa;
  --white: #fff;
  --ink: #1a1d23;
  --ink-soft: #4a5061;
  --mute: #8b91a0;
  --line: #e5e8ee;
  --line-strong: #cdd2dc;
  --primary: #2563eb;
  --primary-soft: #eff6ff;
  --error: #dc2626;
  --error-soft: #fef2f2;
  --warn: #d97706;
  --warn-soft: #fffbeb;
  --ok: #059669;
  --ok-soft: #ecfdf5;
  --card-shadow: 0 1px 3px rgba(0,0,0,.04);
}
* { box-sizing: border-box; }
body {
  margin: 0;
  font-family: -apple-system, BlinkMacSystemFont, "Hiragino Sans", "Yu Gothic", "Meiryo", sans-serif;
  background: var(--bg);
  color: var(--ink);
  font-size: 14px;
  line-height: 1.6;
  padding-bottom: 80px;
}

.top-bar {
  background: var(--white);
  border-bottom: 1px solid var(--line);
  padding: 14px 28px;
  display: flex;
  align-items: center;
  gap: 12px;
  position: sticky;
  top: 0;
  z-index: 30;
}
.top-title { font-size: 16px; font-weight: 600; margin: 0; }
.top-sub { font-size: 12px; color: var(--mute); margin-left: auto; }

.app {
  display: grid;
  grid-template-columns: 260px 1fr;
  max-width: 1200px;
  margin: 16px auto 0;
  gap: 20px;
  align-items: flex-start;
  padding: 0 16px;
}

.nav-wrap { position: sticky; top: 70px; align-self: flex-start; }
.nav {
  background: var(--white);
  border: 1px solid var(--line);
  border-radius: 8px;
  padding: 16px 0 12px;
  box-shadow: var(--card-shadow);
  max-height: calc(100vh - 100px);
  overflow-y: auto;
}
.nav-header {
  font-size: 11px;
  color: var(--mute);
  font-weight: 600;
  padding: 0 16px 8px;
  letter-spacing: .08em;
  text-transform: uppercase;
  border-bottom: 1px solid var(--line);
  margin-bottom: 8px;
}
.nav-progress {
  padding: 4px 16px 12px;
  border-bottom: 1px solid var(--line);
  margin-bottom: 8px;
}
.nav-progress-label {
  font-size: 11px;
  color: var(--mute);
  margin-bottom: 4px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.nav-progress-label .count {
  font-size: 13px;
  color: var(--ink);
  font-weight: 600;
}
.nav-progress-bar {
  height: 6px;
  background: var(--line);
  border-radius: 3px;
  overflow: hidden;
}
.nav-progress-bar > div {
  height: 100%;
  background: var(--ok);
  transition: width .25s;
}
.nav-item {
  display: flex;
  align-items: center;
  padding: 10px 16px;
  cursor: pointer;
  gap: 10px;
  font-size: 13px;
  color: var(--ink-soft);
  border-left: 3px solid transparent;
  transition: background .12s;
}
.nav-item:hover { background: var(--primary-soft); }
.nav-item.active {
  background: var(--primary-soft);
  border-left-color: var(--primary);
  color: var(--primary);
  font-weight: 600;
}
.nav-step-num {
  width: 22px;
  height: 22px;
  border-radius: 50%;
  background: var(--bg);
  color: var(--mute);
  display: inline-flex;
  align-items: center;
  justify-content: center;
  font-size: 11px;
  font-weight: 600;
  flex-shrink: 0;
}
.nav-item.active .nav-step-num { background: var(--primary); color: var(--white); }
.nav-item.done .nav-step-num { background: var(--ok); color: var(--white); }
.nav-item.has-err .nav-step-num { background: var(--error); color: var(--white); }
.nav-progress-pill {
  margin-left: auto;
  font-size: 11px;
  color: var(--mute);
  background: var(--bg);
  padding: 2px 8px;
  border-radius: 10px;
  font-variant-numeric: tabular-nums;
}
.nav-progress-pill.done { background: var(--ok-soft); color: var(--ok); }
.nav-progress-pill.has-err { background: var(--error-soft); color: var(--error); }

.main { min-width: 0; }

.section-card {
  background: var(--white);
  border: 1px solid var(--line);
  border-radius: 8px;
  padding: 28px 32px;
  margin-bottom: 16px;
  box-shadow: var(--card-shadow);
}
.section-card-head {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  margin-bottom: 6px;
  gap: 12px;
}
.section-title { font-size: 18px; font-weight: 600; margin: 0; }
.section-step { font-size: 12px; color: var(--mute); font-weight: 500; }
.section-desc {
  font-size: 12px;
  color: var(--mute);
  margin: 0 0 20px;
  padding-bottom: 14px;
  border-bottom: 1px solid var(--line);
}

.field { margin-bottom: 22px; }
.field-label {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 13px;
  margin-bottom: 6px;
  color: var(--ink);
  font-weight: 500;
  flex-wrap: wrap;
}
.cat-badge {
  font-size: 10px;
  padding: 2px 7px;
  border-radius: 3px;
  font-weight: 600;
  letter-spacing: .04em;
}
.cat-badge.req      { background: var(--error-soft);   color: var(--error); }
.cat-badge.req2024  { background: #fce7f3;             color: #be185d; }
.cat-badge.cond-req { background: var(--warn-soft);    color: var(--warn); }
.cat-badge.optional { background: var(--bg);           color: var(--mute); }
.cat-badge.readonly { background: var(--bg);           color: var(--mute); }

.guide-link {
  width: 16px;
  height: 16px;
  border-radius: 50%;
  background: transparent;
  color: var(--mute);
  border: 1px solid var(--line-strong);
  font-size: 10px;
  font-weight: 600;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  font-family: Georgia, serif;
  font-style: italic;
  margin-left: 2px;
  line-height: 1;
}
.guide-link:hover {
  background: var(--bg);
  color: var(--ink-soft);
  border-color: var(--mute);
}

.guide-box {
  background: var(--warn-soft);
  border: 1px solid #fde68a;
  border-radius: 4px;
  padding: 10px 12px;
  margin-bottom: 8px;
  font-size: 12px;
  color: var(--ink-soft);
  line-height: 1.6;
}
.guide-box strong { color: var(--warn); }

.input, textarea.input, select.input {
  width: 100%;
  padding: 9px 12px;
  border: 1px solid var(--line-strong);
  border-radius: 4px;
  font-size: 13px;
  font-family: inherit;
  background: var(--white);
  transition: border-color .12s, box-shadow .12s;
}
.input::placeholder, textarea.input::placeholder { color: #c4c9d4; }
.input:focus, textarea.input:focus, select.input:focus {
  outline: none;
  border-color: var(--primary);
  box-shadow: 0 0 0 3px var(--primary-soft);
}
.field.has-error .input, .field.has-error textarea.input, .field.has-error select.input {
  border-color: var(--error);
  background: var(--error-soft);
}
.input:disabled, textarea.input:disabled, select.input:disabled {
  background: var(--bg);
  color: var(--ink-soft);
  cursor: not-allowed;
}
textarea.input { min-height: 76px; resize: vertical; }
select.input { cursor: pointer; }
.field-error {
  color: var(--error);
  font-size: 12px;
  margin-top: 4px;
  display: flex;
  align-items: center;
  gap: 4px;
  font-weight: 500;
}
.row-inline { display: flex; gap: 8px; align-items: center; }
.row-inline .input { flex: 1; }
.unit { font-size: 12px; color: var(--mute); }
.field-help {
  font-size: 11px;
  color: var(--mute);
  margin-top: 4px;
  line-height: 1.5;
}

.choice-group { display: flex; gap: 8px; flex-wrap: wrap; }
.choice {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 7px 14px;
  border: 1px solid var(--line-strong);
  border-radius: 4px;
  cursor: pointer;
  font-size: 13px;
  background: var(--white);
  transition: all .12s;
}
.choice:hover { border-color: var(--primary); }
.choice input { margin: 0; }
.choice.checked {
  border-color: var(--primary);
  background: var(--primary-soft);
  color: var(--primary);
}

.toggle-switch {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  cursor: pointer;
}
.toggle-track {
  width: 38px;
  height: 22px;
  background: var(--line-strong);
  border-radius: 11px;
  position: relative;
  transition: background .15s;
}
.toggle-thumb {
  width: 18px;
  height: 18px;
  background: var(--white);
  border-radius: 50%;
  position: absolute;
  top: 2px;
  left: 2px;
  transition: left .15s;
  box-shadow: 0 1px 2px rgba(0,0,0,.2);
}
.toggle-switch.on .toggle-track { background: var(--primary); }
.toggle-switch.on .toggle-thumb { left: 18px; }
.toggle-state { font-size: 13px; color: var(--ink-soft); }

/* Time pattern groups for D-1〜D-6 */
.time-pattern {
  border: 1px solid var(--line);
  border-radius: 6px;
  padding: 14px 16px;
  margin-bottom: 10px;
  background: #fafbfc;
}
.time-pattern-title {
  font-size: 12px;
  font-weight: 600;
  color: var(--ink-soft);
  margin: 0 0 12px;
  display: flex;
  align-items: center;
  gap: 6px;
}
.time-pattern-title .small {
  font-size: 10px;
  padding: 2px 7px;
  background: var(--bg);
  border-radius: 3px;
  color: var(--mute);
  font-weight: 600;
}
.time-pattern .field-row { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
.time-pattern .field { margin-bottom: 0; }

/* Repeat groups (E locations) */
.repeat-group {
  border: 1px dashed var(--line-strong);
  border-radius: 6px;
  padding: 14px 16px;
  margin-bottom: 10px;
  background: #fafbfc;
  position: relative;
}
.repeat-group-title {
  font-size: 12px;
  font-weight: 600;
  color: var(--ink-soft);
  margin: 0 0 12px;
  display: flex;
  align-items: center;
  gap: 6px;
}
.repeat-group-title .small {
  font-size: 10px;
  padding: 2px 7px;
  background: var(--bg);
  border-radius: 3px;
  color: var(--mute);
  font-weight: 600;
}
.btn-add {
  background: var(--white);
  border: 1px dashed var(--line-strong);
  padding: 10px 14px;
  border-radius: 6px;
  cursor: pointer;
  color: var(--primary);
  font-size: 12px;
  font-family: inherit;
  font-weight: 500;
  width: 100%;
  margin-bottom: 8px;
}
.btn-add:hover { background: var(--primary-soft); border-color: var(--primary); }
.btn-remove {
  position: absolute;
  top: 10px;
  right: 10px;
  background: transparent;
  border: 1px solid var(--line-strong);
  font-size: 11px;
  padding: 3px 9px;
  border-radius: 3px;
  cursor: pointer;
  color: var(--mute);
  font-family: inherit;
}
.btn-remove:hover { color: var(--error); border-color: var(--error); }

/* Fixed bottom save bar */
.save-bar {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  background: var(--white);
  border-top: 1px solid var(--line);
  padding: 14px 28px;
  display: flex;
  align-items: center;
  gap: 16px;
  z-index: 20;
  box-shadow: 0 -2px 8px rgba(0,0,0,.04);
}
.save-bar .status { font-size: 12px; color: var(--mute); }
.save-bar .status .num { color: var(--ink); font-weight: 600; }
.save-bar .save-actions { margin-left: auto; display: flex; gap: 8px; }
.btn {
  padding: 10px 22px;
  border-radius: 4px;
  font-size: 14px;
  cursor: pointer;
  border: 1px solid var(--line-strong);
  background: var(--white);
  font-family: inherit;
  font-weight: 500;
  transition: all .12s;
}
.btn:hover { background: var(--bg); }
.btn.primary {
  background: var(--primary);
  color: var(--white);
  border-color: var(--primary);
}
.btn.primary:hover { background: #1d4fd1; }

.error-summary {
  background: var(--error-soft);
  border: 1px solid #fecaca;
  border-radius: 6px;
  padding: 14px 16px;
  margin-bottom: 16px;
  font-size: 13px;
  color: var(--error);
}
.error-summary-title { font-weight: 600; margin-bottom: 6px; }
.error-summary ul { margin: 4px 0 0; padding-left: 20px; }
.error-summary li { margin: 2px 0; }
.error-summary a { color: var(--error); text-decoration: underline; cursor: pointer; }

.success-msg {
  background: var(--ok-soft);
  border: 1px solid #a7f3d0;
  border-radius: 6px;
  padding: 14px 16px;
  margin-bottom: 16px;
  font-size: 13px;
  color: var(--ok);
  font-weight: 600;
}

.notice {
  background: var(--warn-soft);
  border-left: 3px solid var(--warn);
  padding: 10px 14px;
  border-radius: 0 4px 4px 0;
  font-size: 12px;
  color: var(--ink-soft);
  margin-bottom: 18px;
  line-height: 1.6;
}

.legend {
  font-size: 11px;
  color: var(--mute);
  padding: 14px 16px 0;
  border-top: 1px solid var(--line);
  margin-top: 8px;
  line-height: 2;
}

@media (max-width: 760px) {
  .app { grid-template-columns: 1fr; padding: 0 8px; }
  .nav-wrap { position: static; }
  .time-pattern .field-row { grid-template-columns: 1fr; }
}
</style>
</head>
<body>

<div class="top-bar">
  <h1 class="top-title">求人作成フォーム</h1>
  <span class="top-sub">v4 ／ ステップ式・自由ナビゲーション</span>
</div>

<div class="app" id="app"></div>

<div class="save-bar">
  <div class="status">
    必須項目 <span class="num" id="status-required">0</span> / <span id="status-required-total">0</span>　・
    任意項目 <span class="num" id="status-optional">0</span> 入力済み
  </div>
  <div class="save-actions">
    <button class="btn primary" id="save-btn">保存</button>
  </div>
</div>

<script>
// ========================================
// SECTIONS (新仕様準拠)
// ========================================
const SECTIONS = [
  {key:'A', name:'企業・募集基本情報', desc:'事業者の基本情報を入力します'},
  {key:'B', name:'仕事内容',           desc:'雇用形態・職種・業務内容など'},
  {key:'C', name:'給与・待遇',         desc:'基本給・手当・賞与・試用期間など'},
  {key:'D', name:'勤務時間・休日',     desc:'就業時間・労働時間制度・休日'},
  {key:'E', name:'就業場所',           desc:'本拠点・複数拠点・転勤・リモート'},
  {key:'F', name:'社会保険・福利厚生', desc:'社会保険加入と福利厚生'},
  {key:'G', name:'応募資格・選考',     desc:'資格・人物像・選考フロー'},
];

// ========================================
// FIELDS (新仕様 / 合計82項目)
// ========================================
const FIELDS = [
  // ---- A. 企業・募集基本情報 (14項目) ----
  {id:'A1', sec:'A', label:'事業者種別', type:'radio', opts:['法人','個人事業主'], reqCat:'req', readonly:true, help:'企業情報より自動選択。編集不可（企業情報登録時に確定）', v:'法人'},
  {id:'A2', sec:'A', label:'募集企業名／屋号', type:'text', reqCat:'req', ph:'例：株式会社○○、○○自動車整備', help:'求人新規作成画面では企業情報からデフォ値を取得'},
  {id:'A3', sec:'A', label:'募集企業名カナ／屋号カナ', type:'text', reqCat:'req', ph:'例：ハンディカブシキガイシャ、マルマルジドウシャセイビ', help:'求人新規作成画面では企業情報からデフォ値を取得'},
  {id:'A4', sec:'A', label:'代表者名', type:'text', reqCat:'cond-req', ph:'例：山田 太郎', showIf:{id:'A1', eq:'個人事業主'}, help:'A-1=個人事業主のとき必須'},
  {id:'A5', sec:'A', label:'法人番号', type:'text', reqCat:'cond-req', ph:'例：1234567890123（13桁）', showIf:{id:'A1', eq:'法人'}, help:'A-1=法人のとき必須（企業情報からデフォ値を取得）'},
  {id:'A6', sec:'A', label:'本社所在地（都道府県）', type:'select', opts:PREFS(), reqCat:'req'},
  {id:'A7', sec:'A', label:'本社所在地（市区町村）', type:'text', reqCat:'req', ph:'例：港区', help:'50文字以内'},
  {id:'A8', sec:'A', label:'本社所在地（町名・番地以降）', type:'text', reqCat:'req', ph:'例：赤坂1-2-3'},
  {id:'A9', sec:'A', label:'電話番号', type:'tel', reqCat:'req', ph:'例：03-1234-5678'},
  {id:'A10',sec:'A', label:'設立年月', type:'month', reqCat:'req'},
  {id:'A11',sec:'A', label:'ホームページ', type:'url', reqCat:'optional', ph:'例：https://example.com'},
  {id:'A12',sec:'A', label:'資本金', type:'text', reqCat:'optional', ph:'例：100億円（2025年1月時点）'},
  {id:'A13',sec:'A', label:'従業員数', type:'text', reqCat:'optional', ph:'例：130名（アルバイトを含む）'},
  {id:'A14',sec:'A', label:'企業紹介・事業内容', type:'textarea', reqCat:'optional', ph:'例：私たちは自動車整備を通じて地域の安全を支える会社です。創業50年の実績と信頼を持ち、若手技術者の育成に力を入れています', help:'会社の特徴・強み・文化を自由に記載。求人一覧・詳細ページのアピール文として使用'},

  // ---- B. 仕事内容 (13項目) ----
  {id:'B1', sec:'B', label:'卒業年', type:'select', opts:['2026年','2027年','2028年','2029年'], reqCat:'req', help:'例：2026 = 2026年3月卒。検索・絞り込み・一覧表示に使用'},
  {id:'B2', sec:'B', label:'職種名', type:'text', reqCat:'req', ph:'例：自動車整備エンジニア、看護師'},
  {id:'B3', sec:'B', label:'職業分野', type:'select', opts:['工業 > IT','工業 > 機械','工業 > 電気・電子','商業','医療・福祉','サービス','その他'], reqCat:'req', help:'学校の分野から選択'},
  {id:'B4', sec:'B', label:'雇用形態', type:'select', opts:['正社員','契約社員'], reqCat:'req', help:'本サービスは正社員・契約社員のみ対象'},
  {id:'B5', sec:'B', label:'労働契約期間', type:'select', opts:['期間の定めなし（無期）','期間の定めあり（有期）'], reqCat:'cond-req', showIf:{id:'B4', eq:'契約社員'}, help:'B-4=契約社員のとき必須'},
  {id:'B6', sec:'B', label:'契約期間', type:'text', reqCat:'cond-req', ph:'例：1年（更新あり）', showIf:{id:'B5', eq:'期間の定めあり（有期）'}},
  {id:'B7', sec:'B', label:'契約更新の有無', type:'radio', opts:['あり','なし','条件付きあり'], reqCat:'cond-req', showIf:{id:'B5', eq:'期間の定めあり（有期）'}},
  {id:'B8', sec:'B', label:'契約更新の基準', type:'textarea', reqCat:'cond-req', ph:'例：業務量・プロジェクトの継続状況／勤務成績・態度／会社の経営状況により判断', showIf:{id:'B7', in:['あり','条件付きあり']}},
  {id:'B9', sec:'B', label:'通算契約期間または更新回数の上限', type:'text', reqCat:'cond-req', ph:'例：通算5年まで／更新3回まで／上限なし', showIf:{id:'B5', eq:'期間の定めあり（有期）'}, help:'上限がない場合は「上限なし」と明記'},
  {id:'B10',sec:'B', label:'求人数（採用人数）', type:'number', reqCat:'req', ph:'例：3', unit:'名'},
  {id:'B11',sec:'B', label:'業務内容', type:'textarea', reqCat:'req', ph:'例：Webアプリケーションの設計・開発・テストを担当していただきます。主な言語はReact/TypeScriptです', guide:{title:'業務内容の記載ガイド', body:'<strong>避けるべき表現：</strong>「営業ガンガン稼げる」「体育会系」「若手のみ」など年齢・性別を限定する表現は審査NG。<br><strong>推奨：</strong>具体的な業務範囲、使用技術、1日の流れなどを記載。'}},
  {id:'B12',sec:'B', label:'業務内容の変更の範囲', type:'textarea', reqCat:'req2024', ph:'例：雇入れ直後：Webエンジニア業務／変更の範囲：会社の定める業務全般（在籍出向の場合は出向先業務を含む）', help:'2024年改正による必須項目。在籍出向の可能性がある場合は出向先業務も含めて明示'},
  {id:'B13',sec:'B', label:'研修・教育制度', type:'textarea', reqCat:'optional', ph:'例：入社後2週間の集合研修、OJT制度あり。外部セミナー参加補助あり'},

  // ---- C. 給与・待遇 (19項目) ----
  {id:'C1', sec:'C', label:'給与形態', type:'select', opts:['月給制','日給月給制','日給制','時給制','年俸制'], reqCat:'req', help:'初期は月給制'},
  {id:'C2', sec:'C', label:'基本給（MIN）', type:'number', reqCat:'req', ph:'例：200000', unit:'円', guide:{title:'最低賃金の取扱い', body:'最低賃金チェックは <strong>基本給 + 定額的手当（C-13）</strong> ベースで計算。通勤手当・家族手当・精皆勤手当（C-14）は算入対象外。C-3に区分別給与を記載している場合も、C-2（MIN値）を基準に最低賃金チェックを実施。'}, help:'全区分の中で最低額を入力。最低賃金チェック対象'},
  {id:'C3', sec:'C', label:'基本給補足', type:'textarea', reqCat:'optional', charLimit:300, ph:'例：修業年数・保有資格により下記の通り　2年制卒（2級自動車整備士）：210,000円　3年制卒（2級自動車整備士）：220,000円　4年制卒（1級自動車整備士）：230,000円'},
  {id:'C4', sec:'C', label:'昇給の有無', type:'radio', opts:['あり','なし'], reqCat:'req', help:'根拠：労働基準法施行規則第5条'},
  {id:'C5', sec:'C', label:'昇給の詳細', type:'text', reqCat:'optional', ph:'例：年1回（4月）、前年度実績：平均5,000円', showIf:{id:'C4', eq:'あり'}},
  {id:'C6', sec:'C', label:'賞与の有無', type:'radio', opts:['あり','なし'], reqCat:'req', help:'契約社員はパート・有期労働法第6条で明示義務あり'},
  {id:'C7', sec:'C', label:'賞与の詳細', type:'text', reqCat:'optional', ph:'例：年2回（6月・12月）、前年度実績：計4ヶ月分', showIf:{id:'C6', eq:'あり'}},
  {id:'C8', sec:'C', label:'締め日・支払日', type:'text', reqCat:'optional', ph:'例：毎月末締め・翌月25日払い', help:'労働基準法第15条で労働条件通知書には必須だが、求人段階は任意'},
  {id:'C9', sec:'C', label:'固定残業代の有無', type:'radio', opts:['あり','なし'], reqCat:'req', guide:{title:'固定残業代の表示義務', body:'固定残業代を導入している場合、<strong>時間数・金額・超過分の扱い</strong>の3点を必須で明示する必要があります（労働基準法）。'}},
  {id:'C10',sec:'C', label:'固定残業代（時間数）', type:'number', reqCat:'cond-req', ph:'例：20', unit:'時間', showIf:{id:'C9', eq:'あり'}},
  {id:'C11',sec:'C', label:'固定残業代（金額）', type:'number', reqCat:'cond-req', ph:'例：30000', unit:'円', showIf:{id:'C9', eq:'あり'}},
  {id:'C12',sec:'C', label:'固定残業時間超過分の扱い', type:'text', reqCat:'cond-req', ph:'例：20時間を超える分は別途割増賃金を支給', showIf:{id:'C9', eq:'あり'}},
  {id:'C13',sec:'C', label:'定額的に支払われる手当（全員一律）', type:'textarea', reqCat:'optional', ph:'例：地域手当（15,000円）※全社員一律支給', help:'毎月全員に定額で支払われるもののみ記載。最低賃金チェック算入対象'},
  {id:'C14',sec:'C', label:'その他手当・条件付き手当', type:'textarea', reqCat:'optional', ph:'例：通勤手当（上限3万円/月）、住宅手当（扶養家族ありの場合2万円/月）', help:'条件付き・実費精算のもの。通勤手当・家族手当・精皆勤手当は最低賃金算入対象外'},
  {id:'C15',sec:'C', label:'退職金制度', type:'radio-with-text', opts:['あり','なし'], reqCat:'optional', textPlaceholder:'例：勤続3年以上・退職一時金制度（企業型DC・中退共など制度名の記載を推奨）'},
  {id:'C16',sec:'C', label:'試用期間の有無', type:'radio', opts:['あり','なし'], reqCat:'req'},
  {id:'C17',sec:'C', label:'試用期間（期間）', type:'number', reqCat:'cond-req', ph:'例：3', unit:'ヶ月', showIf:{id:'C16', eq:'あり'}},
  {id:'C18',sec:'C', label:'試用期間中の労働条件変更', type:'radio', opts:['変更あり（条件詳細は下記）','変更なし（本採用と同条件）'], reqCat:'cond-req', showIf:{id:'C16', eq:'あり'}},
  {id:'C19',sec:'C', label:'試用期間中の条件詳細', type:'text', reqCat:'cond-req', ph:'例：期間中は基本給の95%を支給（月給209,000円）', showIf:{id:'C18', eq:'変更あり（条件詳細は下記）'}},

  // ---- D. 勤務時間・休日 (17項目) ----
  // D1-D6: 就業時間パターン1〜3
  {id:'D1', sec:'D', label:'就業時間（始業1）', type:'time', reqCat:'req', timePattern:1},
  {id:'D2', sec:'D', label:'就業時間（終業1）', type:'time', reqCat:'req', timePattern:1},
  {id:'D3', sec:'D', label:'就業時間（始業2）', type:'time', reqCat:'optional', timePattern:2},
  {id:'D4', sec:'D', label:'就業時間（終業2）', type:'time', reqCat:'optional', timePattern:2},
  {id:'D5', sec:'D', label:'就業時間（始業3）', type:'time', reqCat:'optional', timePattern:3},
  {id:'D6', sec:'D', label:'就業時間（終業3）', type:'time', reqCat:'optional', timePattern:3},
  {id:'D7', sec:'D', label:'休憩時間', type:'number', reqCat:'req', ph:'例：60', unit:'分'},
  {id:'D8', sec:'D', label:'所定労働時間（1日）', type:'number', reqCat:'req', ph:'例：8', unit:'時間'},
  {id:'D9', sec:'D', label:'所定労働時間の補足', type:'textarea', reqCat:'optional', ph:'例：変形労働時間制のため1日最大10時間・週平均40時間以内', help:'D-10の選択により必須化される場合あり（フレックス・裁量・変形労働時間制など）', dynamicReq:'D9'},
  {id:'D10',sec:'D', label:'労働時間制度', type:'select', opts:['通常の固定時間制','交替制（シフト制）','フレックスタイム制','裁量労働制','変形労働時間制'], reqCat:'req'},
  {id:'D10b',sec:'D', label:'変形労働時間制の単位', type:'select', opts:['1ヶ月単位','1年単位','1週間単位（非定型的）'], reqCat:'cond-req', showIf:{id:'D10', eq:'変形労働時間制'}},
  {id:'D11',sec:'D', label:'時間外労働の有無', type:'radio', opts:['あり','なし'], reqCat:'req'},
  {id:'D12',sec:'D', label:'月平均時間外労働時間', type:'number', reqCat:'cond-req', ph:'例：20', unit:'時間', showIf:{id:'D11', eq:'あり'}},
  {id:'D13',sec:'D', label:'36協定の特別条項', type:'check-with-text', opts:['あり'], reqCat:'optional', textPlaceholder:'例：通常を大幅に超える受注集中時等、労使協議の上で月60時間・年480時間まで延長可（年6回限度）', showIf:{id:'D11', eq:'あり'}},
  {id:'D14',sec:'D', label:'休日区分', type:'multicheck', opts:['土曜日','日曜日','祝日','会社指定日'], reqCat:'req'},
  {id:'D15',sec:'D', label:'休日の補足', type:'text', reqCat:'optional', ph:'例：完全週休2日制（土日）、祝日、年末年始（12/29〜1/3）'},
  {id:'D16',sec:'D', label:'年間休日数', type:'number', reqCat:'req', ph:'例：124', unit:'日'},
  {id:'D17',sec:'D', label:'休暇制度', type:'check-with-text', opts:['有給休暇','夏季休暇','慶弔休暇','その他'], reqCat:'optional', textPlaceholder:'例：有給休暇（入社6ヶ月後10日付与）、夏季休暇、慶弔休暇', guide:{title:'有給休暇の法定要件', body:'有給休暇は<strong>入社6ヶ月後・出勤率80%以上で10日付与</strong>が法定（労働基準法第39条）。「試用期間中は有給なし」等の記載は<strong>法令違反</strong>となるため避けてください。'}},

  // ---- E. 就業場所 (9項目) ----
  {id:'E1', sec:'E', label:'都道府県', type:'select', opts:PREFS(), reqCat:'req', help:'1求人票につき1都道府県（最低賃金チェック単位）'},
  // E2〜E5 in locations repeat group
  {id:'E6', sec:'E', label:'転勤の有無', type:'radio-with-text', opts:['なし','あり','条件付きあり'], reqCat:'optional', textPlaceholder:'例：条件の詳細（条件付きあり選択時に記載）'},
  {id:'E7', sec:'E', label:'就業場所の変更の範囲', type:'textarea', reqCat:'optional', ph:'例：雇入れ直後：渋谷本社勤務／変更の範囲：会社の定める事業所（在籍出向の場合は出向先を含む）', help:'在籍出向の可能性がある場合は出向先も含めて記載。E-7とセットで明示'},
  {id:'E8', sec:'E', label:'リモートワーク可否', type:'select', opts:['不可','一部可','フルリモート可'], reqCat:'optional'},
  {id:'E9', sec:'E', label:'受動喫煙防止措置', type:'select', opts:['敷地内全面禁煙','屋内禁煙（屋外喫煙所あり）','喫煙室あり','喫煙可'], reqCat:'req'},

  // ---- F. 社会保険・福利厚生 (7項目) ----
  {id:'F1', sec:'F', label:'健康保険',     type:'checkbox', reqCat:'req', checkLabel:'加入あり'},
  {id:'F2', sec:'F', label:'厚生年金保険', type:'checkbox', reqCat:'req', checkLabel:'加入あり'},
  {id:'F3', sec:'F', label:'雇用保険',     type:'checkbox', reqCat:'req', checkLabel:'加入あり'},
  {id:'F4', sec:'F', label:'労災保険',     type:'checkbox', reqCat:'req', checkLabel:'加入あり'},
  {id:'F5', sec:'F', label:'社会保険加入条件の補足', type:'text', reqCat:'optional', ph:'例：試用期間中の扱いと異なる場合の詳細', help:'試用期間中の扱いと異なる場合等に記載'},
  {id:'F6', sec:'F', label:'社宅・寮制度', type:'text', reqCat:'optional', ph:'例：社員寮あり（月1万円）', help:'現物給付・制度内容を記載。住宅手当（金銭）はC-14へ'},
  {id:'F7', sec:'F', label:'その他福利厚生', type:'textarea', reqCat:'optional', ph:'例：資格取得補助、社員食堂（昼食補助300円/食）、健康診断（年1回）', help:'金銭的給付はC-14（手当）へ記載'},

  // ---- G. 応募資格・選考 (12項目) ----
  {id:'G1', sec:'G', label:'応募要件（必須資格・免許）', type:'textarea', reqCat:'optional', ph:'例：普通自動車免許（AT限定可）、第二種電気工事士', guide:{title:'応募要件の記載ガイド', body:'<strong>避けるべき表現：</strong>年齢・性別・国籍・LGBTQ等の属性を限定または排除する表現は審査NG。「若い方歓迎」「女性のみ」などは法令違反（雇用対策法10条等）。<br><strong>推奨：</strong>業務上必須の資格・スキル・経験で記述。', }, help:'業務上必須のもののみ記載。未経験歓迎とのチェック対象'},
  {id:'G2', sec:'G', label:'歓迎要件（尚可）', type:'textarea', reqCat:'optional', ph:'例：基本情報技術者試験、TOEIC 600点以上', help:'あれば尚可のもの'},
  {id:'G3', sec:'G', label:'求める人物像・スキル', type:'textarea', reqCat:'optional', ph:'例：主体的に行動できる方、チームでの協働を大切にできる方', guide:{title:'求める人物像の記載ガイド', body:'<strong>避けるべき表現：</strong>年齢・性別・国籍・LGBTQ等の属性に関する記述は審査NG。<br><strong>推奨：</strong>業務に必要な行動特性・スキルで記述。'}},
  {id:'G4', sec:'G', label:'留学生歓迎', type:'toggle', onLabel:'歓迎', offLabel:'未設定', reqCat:'optional', help:'ONにした場合「留学生歓迎」として表示される。日本語要件等はG-3に記載'},
  {id:'G5', sec:'G', label:'既卒（卒業後3年以内）歓迎', type:'radio', opts:['歓迎','可','不可'], reqCat:'optional'},
  {id:'G6', sec:'G', label:'選考フロー', type:'textarea', reqCat:'optional', ph:'例：書類選考 → 一次面接（WEB）→ 最終面接（対面）→ 内定'},
  {id:'G7', sec:'G', label:'入社予定時期', type:'month', reqCat:'optional'},
  {id:'G8', sec:'G', label:'募集期間（開始）', type:'date', reqCat:'optional'},
  {id:'G9', sec:'G', label:'募集期間（終了）', type:'date', reqCat:'optional'},
  {id:'G10',sec:'G', label:'担当者・問い合わせ先', type:'text', reqCat:'optional', ph:'例：人事部 採用担当：田中　TEL: 03-XXXX-XXXX'},
  {id:'G11',sec:'G', label:'応募方法・持ち物', type:'textarea', reqCat:'req', ph:'例：履歴書を以下のメールアドレスまでお送りください。jinji@handy.school', help:'応募手順と応募時に必要な書類等をまとめて記載'},
  {id:'G12',sec:'G', label:'求人ページURL', type:'url', reqCat:'optional', ph:'例：https://example.com/apply', help:'企業の採用ページ等。デジタル送付時にも使用'},
];

// E section locations: 4 fields per location
const E_LOC_FIELDS = [
  {id:'E2', label:'郵便番号',          type:'text', reqCat:'optional', ph:'例：150-0002'},
  {id:'E3', label:'市区町村',          type:'text', reqCat:'req',      ph:'例：渋谷区'},
  {id:'E4', label:'町名/番地以降',     type:'text', reqCat:'optional', ph:'例：渋谷1-2-3 〇〇ビル5F'},
  {id:'E5', label:'店舗名/施設名',     type:'text', reqCat:'optional', ph:'例：〇〇渋谷本店'},
];

// Initialize empty values
FIELDS.forEach(f => {
  if (f.v !== undefined) return; // skip if already set
  if (f.type === 'multicheck' || f.type === 'check-with-text') f.v = [];
  else if (f.type === 'checkbox' || f.type === 'toggle') f.v = false;
  else f.v = '';
  if (f.type === 'radio-with-text' || f.type === 'check-with-text') f.textV = '';
});

function PREFS() {
  return ['北海道','青森県','岩手県','宮城県','秋田県','山形県','福島県','茨城県','栃木県','群馬県','埼玉県','千葉県','東京都','神奈川県','新潟県','富山県','石川県','福井県','山梨県','長野県','岐阜県','静岡県','愛知県','三重県','滋賀県','京都府','大阪府','兵庫県','奈良県','和歌山県','鳥取県','島根県','岡山県','広島県','山口県','徳島県','香川県','愛媛県','高知県','福岡県','佐賀県','長崎県','熊本県','大分県','宮崎県','鹿児島県','沖縄県'];
}

const SEC_NOTICES = {
  D: '⚠️ <strong>労働時間制度ごとの記載要件</strong>：通常の固定時間制／交替制／フレックスタイム制／裁量労働制／変形労働時間制で必要な記載が異なる（労働基準法32条〜38条の4）。フレックス・裁量・変形を選択すると D-9 補足が必須化されます。',
  E: '📌 <strong>設計方針</strong>：求人票の単位は「1企業 × 1都道府県 × 1職種」。最低賃金チェックは都道府県で一意に決まる。同一都道府県内に複数拠点がある場合は拠点を追加する。',
};

// ========================================
// State
// ========================================
let currentSec = 'A';
let errors = {};
let touched = {};
let submitted = false;
let lastSuccess = false;
let openGuides = {};
let eLocations = [{'E2':'', 'E3':'', 'E4':'', 'E5':''}];

// ========================================
// Utilities
// ========================================
function getFieldValue(id) { const f = FIELDS.find(x => x.id === id); return f ? f.v : ''; }

function isVisible(field) {
  if (!field.showIf) return true;
  const c = field.showIf;
  const v = getFieldValue(c.id);
  let ok = c.eq !== undefined ? v === c.eq : (c.in ? c.in.includes(v) : true);
  if (c.and) {
    const v2 = getFieldValue(c.and.id);
    const ok2 = c.and.eq !== undefined ? v2 === c.and.eq : (c.and.in ? c.and.in.includes(v2) : true);
    ok = ok && ok2;
  }
  return ok;
}

// Dynamic required: D-9 becomes required for certain D-10 values
function dynamicReqCat(field) {
  if (field.dynamicReq === 'D9') {
    const d10 = getFieldValue('D10');
    if (['フレックスタイム制','裁量労働制','変形労働時間制'].includes(d10)) {
      return 'cond-req';
    }
  }
  return field.reqCat;
}

function isRequiredNow(field) {
  if (!isVisible(field)) return false;
  if (field.readonly) return false;
  const cat = dynamicReqCat(field);
  return cat === 'req' || cat === 'req2024' || cat === 'cond-req';
}

function fieldIsEmpty(f, v) {
  if (f.type === 'checkbox' || f.type === 'toggle') return v !== true;
  if (f.type === 'multicheck' || f.type === 'check-with-text') return !v || (Array.isArray(v) && v.length === 0);
  if (f.type === 'radio-with-text') return !v;
  return v === undefined || v === null || String(v).trim() === '';
}

function validateField(field) {
  if (!isVisible(field)) return null;
  if (field.readonly) return null;
  const v = field.v;
  if (isRequiredNow(field) && fieldIsEmpty(field, v)) return '必須項目です';
  if (field.charLimit && typeof v === 'string' && v.length > field.charLimit) {
    return `${field.charLimit}文字以内（現在${v.length}文字）`;
  }
  return null;
}

function validateAll() {
  const errs = {};
  FIELDS.forEach(f => {
    if (!isVisible(f)) return;
    const e = validateField(f);
    if (e) errs[f.id] = e;
  });
  E_LOC_FIELDS.forEach(tpl => {
    eLocations.forEach((loc, i) => {
      const required = tpl.reqCat === 'req' && i === 0;
      if (required && fieldIsEmpty(tpl, loc[tpl.id])) errs[`${tpl.id}@${i}`] = '必須項目です';
    });
  });
  return errs;
}

function getRequiredProgress(sec) {
  let total = 0, filled = 0;
  FIELDS.filter(f => (sec ? f.sec === sec : true) && isVisible(f) && isRequiredNow(f)).forEach(f => {
    total++;
    if (!fieldIsEmpty(f, f.v)) filled++;
  });
  if (!sec || sec === 'E') {
    E_LOC_FIELDS.filter(t => t.reqCat === 'req').forEach(t => {
      total++;
      if (!fieldIsEmpty(t, eLocations[0][t.id])) filled++;
    });
  }
  return {total, filled};
}

function getOptionalFilledCount() {
  let n = 0;
  FIELDS.forEach(f => {
    if (!isVisible(f)) return;
    const cat = dynamicReqCat(f);
    if (cat !== 'optional') return;
    if (!fieldIsEmpty(f, f.v)) n++;
  });
  return n;
}

function sectionErrorCount(sec) {
  return Object.keys(errors).filter(k => {
    const baseId = k.split('@')[0];
    const f = FIELDS.find(x => x.id === baseId);
    if (f) return f.sec === sec;
    if (sec === 'E' && E_LOC_FIELDS.some(x => x.id === baseId)) return true;
    return false;
  }).length;
}

// ========================================
// Handlers
// ========================================
function onFieldInput(id, val) {
  const f = FIELDS.find(x => x.id === id); if (!f) return;
  f.v = val;
  updateSaveBar();
}
function onFieldChange(id, val) {
  const f = FIELDS.find(x => x.id === id); if (!f) return;
  f.v = val;
  if (errors[id]) { const e = validateField(f); if (!e) delete errors[id]; }
  render();
}
function onFieldText(id, textVal) {
  const f = FIELDS.find(x => x.id === id); if (!f) return;
  f.textV = textVal;
}
function onMultiCheck(id, optVal, checked) {
  const f = FIELDS.find(x => x.id === id); if (!f) return;
  if (!Array.isArray(f.v)) f.v = [];
  if (checked) { if (!f.v.includes(optVal)) f.v.push(optVal); }
  else { f.v = f.v.filter(x => x !== optVal); }
  if (errors[id]) { const e = validateField(f); if (!e) delete errors[id]; }
  render();
}
function onToggle(id) {
  const f = FIELDS.find(x => x.id === id); if (!f) return;
  f.v = !f.v;
  render();
}
function onFieldBlur(id) {
  touched[id] = true;
  const f = FIELDS.find(x => x.id === id); if (!f) return;
  const e = validateField(f);
  if (e) errors[id] = e; else delete errors[id];
  render();
}

function onLocChange(idx, fieldId, val) { eLocations[idx][fieldId] = val; updateSaveBar(); }
function onLocBlur(idx, fieldId) {
  const tpl = E_LOC_FIELDS.find(x => x.id === fieldId);
  const required = tpl.reqCat === 'req' && idx === 0;
  const v = eLocations[idx][fieldId];
  const ek = `${fieldId}@${idx}`;
  if (required && fieldIsEmpty(tpl, v)) errors[ek] = '必須項目です'; else delete errors[ek];
  render();
}
function addLocation() { eLocations.push({'E2':'','E3':'','E4':'','E5':''}); render(); }
function removeLocation(idx) {
  if (eLocations.length === 1) return;
  eLocations.splice(idx, 1);
  Object.keys(errors).forEach(k => { if (k.endsWith('@'+idx)) delete errors[k]; });
  render();
}

function toggleGuide(id) { openGuides[id] = !openGuides[id]; render(); }

function navTo(secKey) {
  currentSec = secKey;
  window.scrollTo({top:0, behavior:'smooth'});
  render();
}

function onSave() {
  errors = validateAll();
  Object.keys(errors).forEach(k => touched[k] = true);
  submitted = true;
  if (Object.keys(errors).length === 0) { lastSuccess = true; render(); return; }
  lastSuccess = false;
  const firstErr = SECTIONS.find(s => sectionErrorCount(s.key) > 0);
  if (firstErr) {
    currentSec = firstErr.key;
    window.scrollTo({top:0, behavior:'smooth'});
  }
  render();
}

// ========================================
// Render
// ========================================
function escAttr(s) { return String(s ?? '').replace(/&/g,'&amp;').replace(/"/g,'&quot;').replace(/</g,'&lt;').replace(/>/g,'&gt;'); }

function catBadge(reqCat) {
  if (reqCat === 'req')        return '<span class="cat-badge req">必須</span>';
  if (reqCat === 'req2024')    return '<span class="cat-badge req2024">2024追加・必須</span>';
  if (reqCat === 'cond-req')   return '<span class="cat-badge cond-req">条件付き必須</span>';
  if (reqCat === 'optional')   return '<span class="cat-badge optional">任意</span>';
  return '';
}

function renderGuideLink(f) {
  if (!f.guide) return '';
  return `<a class="guide-link" onclick="toggleGuide('${f.id}')" title="記載ガイドを表示">i</a>`;
}
function renderGuideBox(f) {
  if (!f.guide || !openGuides[f.id]) return '';
  return `<div class="guide-box"><strong>${escAttr(f.guide.title)}</strong><br>${f.guide.body}</div>`;
}

function renderField(f) {
  if (!isVisible(f)) return '';
  const err = errors[f.id];
  const cls = err ? 'field has-error' : 'field';
  const effectiveCat = dynamicReqCat(f);

  const readonlyBadge = f.readonly ? '<span class="cat-badge readonly" style="margin-left:4px;">編集不可</span>' : '';
  const label = `<div class="field-label">
    <span>${f.label}</span>
    ${catBadge(effectiveCat)}
    ${readonlyBadge}
    ${renderGuideLink(f)}
  </div>`;

  let input = '';
  const onB = `onblur="onFieldBlur('${f.id}')"`;
  const onIn = `oninput="onFieldInput('${f.id}', this.value)"`;
  const onCh = `onchange="onFieldChange('${f.id}', this.value); onFieldBlur('${f.id}')"`;
  const v = f.v ?? '';
  const ph = f.ph ? `placeholder="${escAttr(f.ph)}"` : '';
  const dis = f.readonly ? 'disabled' : '';

  if (f.type === 'text' || f.type === 'tel' || f.type === 'url') {
    input = `<input class="input" type="text" value="${escAttr(v)}" ${ph} ${dis} ${onIn} ${onB} />`;
  } else if (f.type === 'number') {
    const unit = f.unit ? `<span class="unit">${f.unit}</span>` : '';
    input = `<div class="row-inline"><input class="input" type="number" value="${escAttr(v)}" ${ph} ${dis} ${onIn} ${onB} />${unit}</div>`;
  } else if (f.type === 'time') {
    input = `<input class="input" type="time" value="${escAttr(v)}" ${dis} ${onIn} ${onB} />`;
  } else if (f.type === 'date') {
    input = `<input class="input" type="date" value="${escAttr(v)}" ${dis} ${onIn} ${onB} />`;
  } else if (f.type === 'month') {
    input = `<input class="input" type="month" value="${escAttr(v)}" ${dis} ${onIn} ${onB} />`;
  } else if (f.type === 'textarea') {
    input = `<textarea class="input" ${ph} ${dis} ${onIn} ${onB}>${escAttr(v)}</textarea>`;
    if (f.charLimit) input += `<div class="field-help">最大 ${f.charLimit} 文字（現在 ${String(v).length}）</div>`;
  } else if (f.type === 'select') {
    input = `<select class="input" ${onCh} ${dis}>
      <option value="">選択してください</option>
      ${f.opts.map(o => `<option value="${escAttr(o)}" ${o===v?'selected':''}>${escAttr(o)}</option>`).join('')}
    </select>`;
  } else if (f.type === 'radio') {
    input = `<div class="choice-group">
      ${f.opts.map(o => `
        <label class="choice ${o===v?'checked':''}">
          <input type="radio" name="${f.id}" value="${escAttr(o)}" ${o===v?'checked':''} ${dis}
            onchange="onFieldChange('${f.id}', '${escAttr(o)}'); onFieldBlur('${f.id}')">
          ${escAttr(o)}
        </label>`).join('')}
    </div>`;
  } else if (f.type === 'checkbox') {
    input = `<label class="choice ${v===true?'checked':''}">
      <input type="checkbox" ${v===true?'checked':''}
        onchange="onFieldChange('${f.id}', this.checked); onFieldBlur('${f.id}')">
      ${escAttr(f.checkLabel || 'はい')}
    </label>`;
  } else if (f.type === 'multicheck') {
    const arr = Array.isArray(v) ? v : [];
    input = `<div class="choice-group">
      ${f.opts.map(o => `
        <label class="choice ${arr.includes(o)?'checked':''}">
          <input type="checkbox" value="${escAttr(o)}" ${arr.includes(o)?'checked':''}
            onchange="onMultiCheck('${f.id}', '${escAttr(o)}', this.checked); onFieldBlur('${f.id}')">
          ${escAttr(o)}
        </label>`).join('')}
    </div>`;
  } else if (f.type === 'check-with-text') {
    const arr = Array.isArray(v) ? v : [];
    input = `<div class="choice-group">
      ${f.opts.map(o => `
        <label class="choice ${arr.includes(o)?'checked':''}">
          <input type="checkbox" value="${escAttr(o)}" ${arr.includes(o)?'checked':''}
            onchange="onMultiCheck('${f.id}', '${escAttr(o)}', this.checked); onFieldBlur('${f.id}')">
          ${escAttr(o)}
        </label>`).join('')}
    </div>
    <input class="input" style="margin-top:8px;" type="text"
      placeholder="${escAttr(f.textPlaceholder || '')}"
      value="${escAttr(f.textV || '')}"
      oninput="onFieldText('${f.id}', this.value)">`;
  } else if (f.type === 'radio-with-text') {
    const showText = (v === 'あり' || v === '条件付きあり' || v === '変更あり（条件詳細は下記）');
    input = `<div class="choice-group">
      ${f.opts.map(o => `
        <label class="choice ${o===v?'checked':''}">
          <input type="radio" name="${f.id}" value="${escAttr(o)}" ${o===v?'checked':''}
            onchange="onFieldChange('${f.id}', '${escAttr(o)}'); onFieldBlur('${f.id}')">
          ${escAttr(o)}
        </label>`).join('')}
    </div>
    ${showText ? `<input class="input" style="margin-top:8px;" type="text"
      placeholder="${escAttr(f.textPlaceholder || '')}"
      value="${escAttr(f.textV || '')}"
      oninput="onFieldText('${f.id}', this.value)">` : ''}`;
  } else if (f.type === 'toggle') {
    input = `<div class="toggle-switch ${v===true?'on':''}" onclick="onToggle('${f.id}')">
      <div class="toggle-track"><div class="toggle-thumb"></div></div>
      <span class="toggle-state">${v===true ? (f.onLabel||'ON') : (f.offLabel||'OFF')}</span>
    </div>`;
  }

  const errHtml = err ? `<div class="field-error">⚠ ${err}</div>` : '';
  const help = f.help ? `<div class="field-help">${escAttr(f.help)}</div>` : '';
  const guideBox = renderGuideBox(f);

  return `<div class="${cls}">${label}${guideBox}${input}${errHtml}${help}</div>`;
}

function renderTimePattern(patternNum, fieldIds, requiredFlag) {
  const fields = fieldIds.map(id => FIELDS.find(f => f.id === id));
  return `<div class="time-pattern">
    <div class="time-pattern-title">
      就業時間パターン${patternNum}
      <span class="small">${requiredFlag ? '必須' : '任意'}</span>
    </div>
    <div class="field-row">
      ${fields.map(f => renderField(f)).join('')}
    </div>
  </div>`;
}

function renderRepeatingLocation(idx) {
  const removable = idx > 0;
  return `<div class="repeat-group">
    <div class="repeat-group-title">
      拠点${idx + 1}
      <span class="small">${idx === 0 ? '必須' : '任意'}</span>
      ${removable ? `<button class="btn-remove" onclick="removeLocation(${idx})">削除</button>` : ''}
    </div>
    ${E_LOC_FIELDS.map(tpl => {
      const ek = `${tpl.id}@${idx}`;
      const err = errors[ek];
      const required = tpl.reqCat === 'req' && idx === 0;
      const cls = err ? 'field has-error' : 'field';
      return `<div class="${cls}">
        <div class="field-label">
          <span>${tpl.label}</span>
          ${required ? catBadge('req') : catBadge('optional')}
        </div>
        <input class="input" type="text" value="${escAttr(eLocations[idx][tpl.id] || '')}"
          placeholder="${escAttr(tpl.ph || '')}"
          oninput="onLocChange(${idx}, '${tpl.id}', this.value)"
          onblur="onLocBlur(${idx}, '${tpl.id}')">
        ${err ? `<div class="field-error">⚠ ${err}</div>` : ''}
      </div>`;
    }).join('')}
  </div>`;
}

function renderSectionCard(sec) {
  const idx = SECTIONS.findIndex(s => s.key === sec.key);
  const notice = SEC_NOTICES[sec.key] ? `<div class="notice">${SEC_NOTICES[sec.key]}</div>` : '';

  let body = '';
  if (sec.key === 'D') {
    body += `<div style="margin:8px 0 10px;font-size:12px;font-weight:600;color:var(--ink-soft);">就業時間（最大3パターン）</div>`;
    body += renderTimePattern(1, ['D1','D2'], true);
    body += renderTimePattern(2, ['D3','D4'], false);
    body += renderTimePattern(3, ['D5','D6'], false);
    body += renderField(FIELDS.find(f => f.id === 'D7'));
    body += renderField(FIELDS.find(f => f.id === 'D8'));
    body += renderField(FIELDS.find(f => f.id === 'D9'));
    body += renderField(FIELDS.find(f => f.id === 'D10'));
    body += renderField(FIELDS.find(f => f.id === 'D10b'));
    body += renderField(FIELDS.find(f => f.id === 'D11'));
    body += renderField(FIELDS.find(f => f.id === 'D12'));
    body += renderField(FIELDS.find(f => f.id === 'D13'));
    body += renderField(FIELDS.find(f => f.id === 'D14'));
    body += renderField(FIELDS.find(f => f.id === 'D15'));
    body += renderField(FIELDS.find(f => f.id === 'D16'));
    body += renderField(FIELDS.find(f => f.id === 'D17'));
  } else if (sec.key === 'E') {
    body += renderField(FIELDS.find(f => f.id === 'E1'));
    body += `<div style="margin:14px 0 10px;font-size:12px;font-weight:600;color:var(--ink-soft);">勤務拠点（同一都道府県内に複数ある場合は追加）</div>`;
    body += eLocations.map((_, i) => renderRepeatingLocation(i)).join('');
    body += `<button class="btn-add" onclick="addLocation()">＋ 拠点を追加する</button>`;
    body += renderField(FIELDS.find(f => f.id === 'E6'));
    body += renderField(FIELDS.find(f => f.id === 'E7'));
    body += renderField(FIELDS.find(f => f.id === 'E8'));
    body += renderField(FIELDS.find(f => f.id === 'E9'));
  } else {
    FIELDS.filter(f => f.sec === sec.key).forEach(f => { body += renderField(f); });
  }

  return `<div class="section-card">
    <div class="section-card-head">
      <h2 class="section-title">${sec.name}</h2>
      <span class="section-step">セクション ${idx + 1} / ${SECTIONS.length}</span>
    </div>
    <p class="section-desc">${sec.desc}</p>
    ${notice}
    ${body}
  </div>`;
}

function renderSidebar() {
  const overall = getRequiredProgress();
  const pct = overall.total ? (overall.filled / overall.total) * 100 : 0;
  return `<div class="nav-wrap"><div class="nav">
    <div class="nav-header">セクション</div>
    <div class="nav-progress">
      <div class="nav-progress-label">
        <span>必須項目の進捗</span>
        <span class="count">${overall.filled} / ${overall.total}</span>
      </div>
      <div class="nav-progress-bar"><div style="width:${pct}%"></div></div>
    </div>
    ${SECTIONS.map((s, i) => {
      const p = getRequiredProgress(s.key);
      const ec = sectionErrorCount(s.key);
      const active = currentSec === s.key;
      const hasErr = ec > 0;
      const done = p.total > 0 && p.filled === p.total;
      const cls = `nav-item ${active?'active':''} ${hasErr?'has-err':done?'done':''}`;
      const pillCls = hasErr ? 'has-err' : (done ? 'done' : '');
      const pillText = hasErr ? `⚠ ${ec}` : `${p.filled}/${p.total}`;
      return `<div class="${cls}" onclick="navTo('${s.key}')">
        <span class="nav-step-num">${i+1}</span>
        <span>${s.name}</span>
        <span class="nav-progress-pill ${pillCls}">${pillText}</span>
      </div>`;
    }).join('')}
    <div class="legend">
      ${catBadge('req')} 必須<br>
      ${catBadge('req2024')} 2024追加<br>
      ${catBadge('cond-req')} 条件付き必須<br>
      ${catBadge('optional')} 任意
    </div>
  </div></div>`;
}

function renderErrorSummary() {
  const keys = Object.keys(errors);
  if (!submitted || keys.length === 0) return '';
  const items = keys.map(k => {
    const baseId = k.split('@')[0];
    const f = FIELDS.find(x => x.id === baseId) || E_LOC_FIELDS.find(x => x.id === baseId);
    const label = f ? f.label : baseId;
    const sec = f && f.sec ? f.sec : (E_LOC_FIELDS.some(x => x.id === baseId) ? 'E' : '');
    return `<li><a onclick="navTo('${sec}')">${label}</a> — ${errors[k]}</li>`;
  }).join('');
  return `<div class="error-summary">
    <div class="error-summary-title">⚠ 入力エラーが ${keys.length} 件あります</div>
    <ul>${items}</ul>
  </div>`;
}

function renderSuccess() {
  if (!lastSuccess) return '';
  return `<div class="success-msg">✓ 必須項目すべて入力されました（モック：実際の保存は行いません）</div>`;
}

function render() {
  const sec = SECTIONS.find(s => s.key === currentSec);
  document.getElementById('app').innerHTML = `${renderSidebar()}
  <div class="main">
    ${renderErrorSummary()}
    ${renderSuccess()}
    ${renderSectionCard(sec)}
  </div>`;
  updateSaveBar();
}

function updateSaveBar() {
  const overall = getRequiredProgress();
  document.getElementById('status-required').textContent = overall.filled;
  document.getElementById('status-required-total').textContent = overall.total;
  document.getElementById('status-optional').textContent = getOptionalFilledCount();
}

document.getElementById('save-btn').addEventListener('click', onSave);
render();
</script>
</body>
</html>
