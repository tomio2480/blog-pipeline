# Architecture

本ドキュメントは `blog-pipeline` の全体設計を記す．音声メモを起点としたブログ執筆支援システムにおける，再利用可能な汎用部分の役割と構造を定義する．個人化された素材・原稿・固有名詞辞書は別の Private リポジトリで扱う前提とする．

## 📚 目次

- 🎯 目的
- 🏛️ 全体パイプライン
- 📂 リポジトリ構成と提供物
- 🤖 Subagent と Skill の設計
- 🏷️ タグの三層構成
- 🛤️ 段階的実装フェーズ
- 🔐 取り扱い方針
- 🔀 個人化版リポジトリとの分離運用
- 📖 用語集

## 🎯 目的

執筆者が音声メモを録音してから，はてなブログへ下書き投稿するまでの一連の流れを Claude Code の Subagent と Skill で支援する．本リポジトリはこの流れの中で OSS として再利用できる部分を提供する．

達成したいゴールは以下のとおり．

- 録音から下書き投稿までを少ない手数で進められること
- 文体や固有名詞の癖を保ったまま生成できること
- 機械校正と内容レビューの両方が走ること
- 公開判断は人間が必ず行うこと
- 既存契約以外の追加課金を発生させないこと

非ゴールは以下のとおり．

- 自動公開機能は実装しない
- 多人数執筆や共同編集は対象外
- 音声以外のソース（Notion・Obsidian 等）からの取り込みは対象外
- 商用展開は想定しない

## 🏛️ 全体パイプライン

執筆者（人間）は録音と人間メモの手書き，および公開判断を担当する．それ以外の工程はスクリプトと Claude Code の Subagent・Skill で処理する．

図 1 全体構成（左が入力，右が出力）．録音音声から文字起こしと素材生成を経て，はてなブログの下書き投稿へ至る流れの図である．

```
[人間 録音]
    ↓
[transcribe-audio]     transcription-tool で文字起こし（vocabulary.yml は任意入力）
    ↓
[人間 メモ Markdown 手書き]  音声と共通の basename で対応づけ
    ↓
[build_material.py]  人間メモ + 生文字起こし → 2 セクション素材
    ↓
[materials/raw/*.md]
    ↓
[Claude Code Opus（手動トリガー）]
    ├── [transcript-corrector Subagent]  固有名詞辞書で校正
    ├── [Haiku Subagent]                 要約・タグ付け（並列）
    ├── [Sonnet Subagent]                記事案・本文ドラフト
    └── [Opus 本体]                       全体方針・最終レビュー
    ↓
[materials/corrected/*.md]
    ↓
[textlint + prh]  機械校正
    ↓
[Markdown ドラフト]
    ↓
[はてなブログ AtomPub]  常に下書きとして投稿
    ↓
[人間 公開判断]
```

文字起こしは外部 CLI `transcribe-audio` をローカルで実行する．実体は `transcription-tool` が所有し，`vocabulary.yml` を渡した場合は canonical 語を初期プロンプトへ注入する．
`build_material.py` は人間メモのフロントマターを行単位で区切る．フロントマターが空でも，本文中の水平線はそのまま残す．
固有名詞校閲・構造化・リンク整理は `blog-private` 側の Claude Subagent が担当する．
旧来の Evernote／ENEX 経路は非推奨とする．`parse_enex.py` は既存素材の変換用に残置する．
`generate_prompts.py` による Evernote AI 連携も 2026-06-12 に廃止した．
これにより Evernote 購読への依存を解消し，処理がローカルで完結する．

## 📂 リポジトリ構成と提供物

```
blog-pipeline/
├─ scripts/
│  ├─ build_material.py       人間メモ + 生文字起こし → 2 セクション素材（フェーズ 7）
│  ├─ parse_enex.py           ENEX → Markdown（非推奨．旧素材変換用）
│  ├─ list_materials.py       素材一覧の取得
│  ├─ build_dictionary.py     形態素解析で固有名詞辞書を更新
│  ├─ publish.py              AtomPub 投稿・更新（常に下書き）
│  └─ prompt-maker/
│     ├─ generate_prompts.py  Evernote AI プロンプト生成（非推奨，2026-06-12 廃止）
│     ├─ test_generate_prompts.py
│     ├─ README.md
│     └─ templates/           プロンプトテンプレート（3 段階）
├─ skill-templates/
│  ├─ writing-style/          文体プロファイルを参照する Skill ひな形
│  ├─ propose-articles/       テーマ横断の記事案生成 Skill ひな形
│  ├─ structure-note/         ノート構造化 Skill ひな形
│  └─ review-draft/           レビュー Skill ひな形
├─ agent-templates/
│  ├─ transcript-corrector.md  Sonnet または Haiku Subagent
│  ├─ note-summarizer.md       Haiku Subagent
│  ├─ note-tagger.md           Haiku Subagent
│  ├─ article-proposer.md      Sonnet Subagent
│  ├─ article-drafter.md       Sonnet Subagent
│  └─ draft-reviewer.md        Sonnet または Opus Subagent
├─ examples/                  サンプル設定とサンプル入出力
├─ materials/                 素材置き場（.gitignore で除外．利用者がローカルで生成）
│  ├─ raw/                    parse_enex.py が ENEX から書き出す
│  └─ corrected/              transcript-corrector が校正したもの
├─ .textlintrc.json           textlint 設定
├─ prh.yml                    prh 辞書
├─ .markdownlint-cli2.yaml    markdownlint 設定
├─ LICENSE                    MIT
└─ README.md
```

## 🤖 Subagent と Skill の設計

判断軸は 3 つある．

- 出力が決定論的か（同じ入力で同じ出力になるか）
- 文脈理解が必要か（前後関係や暗黙知を読む必要があるか）
- 人間との対話が前提か

表 1 工程別の担当．

| 工程 | 担当 | モデル | 理由 |
|---|---|---|---|
| 音声録音 | 人間 | - | 既存習慣に載せる |
| 文字起こし | 外部 CLI `transcribe-audio` | - | ローカルで決定論的に実行 |
| 人間メモ手書き | 人間 | - | URL・関連資料の補足 |
| 2 セクション素材生成 | スクリプト（`build_material.py`）| - | 決定論的 |
| ENML → Markdown 変換（非推奨）| スクリプト（`parse_enex.py`）| - | 旧素材変換用 |
| 文字起こし校正（固有名詞補正）| Subagent | Sonnet または Haiku | 辞書照合と文脈判断のミックス |
| 形態素解析・辞書構築 | スクリプト | - | 決定論的 |
| ノート要約（200 字）| Subagent | Haiku | 量が多く単純判断 |
| タグ推定 | Subagent | Haiku | 量が多く単純判断 |
| 記事案クラスタリング | Skill 内（メイン会話）| Opus | 文脈横断と判断はメイン会話の Opus 本体で行う |
| 章立て | Subagent | Sonnet | 整合性判断が必要 |
| 本文ドラフト作成 | Subagent | Sonnet | 文体判断が必要 |
| textlint | スクリプト | - | 決定論的 |
| 内容レビュー | Subagent | Sonnet または Opus | 論旨判断が必要 |
| 全体方針調整 | Opus 本体 | Opus | 設計判断 |
| 投稿前の最終確認 | Opus 本体 | Opus | 人間との対話前提 |

Skill はオーケストレーション役，Subagent は個別タスクの実行役とする．
たとえば `propose-articles` Skill のなかでは次の流れを書く．
利用者の素材ディレクトリ配下のファイルを `note-summarizer` Subagent に並列で渡す．
戻った要約をメイン会話の Opus がクラスタリングする．

## 🏷️ タグの三層構成

本システムはタグを目的別に 3 層へ分ける．各層は生成の主体と用途が異なり，相互に二重管理しない．

- 素材レベル：`auto_tags`．補正済み素材ごとに `note-tagger` が推定し，`.summary.yml` サイドカーへ書き出す．記事案づくりの手掛かりとして使う．
- 記事レベル：`themes`．記事案（`proposals/`）の力点を示す．`article-proposer` が outline へ永続化し，`article-drafter` が本文化の steering として読む．
- 公開分類：`categories`．はてなブログのカテゴリーに対応し，`publish.py` が投稿時に送る．既存カテゴリーを優先して選ぶ．

記事レベルタグの正体は `themes` である．新フィールドは足さず既存の `themes` を再利用し，二重管理を避ける．どの値を採るかの判断は個人化版が担い，汎用側は層の規約のみを定める．

## 🛤️ 段階的実装フェーズ

実装は 0 から 7 までの 8 フェーズで進める．本リポジトリで提供する成果物の範囲を以下に示す．

| フェーズ | 提供する成果物 | 状態 |
|---|---|---|
| 0 | リポジトリ作成と初期構造，CLAUDE.md，ARCHITECTURE.md，md-lint workflow，Dependabot | 完了 |
| 1 | `parse_enex.py`，`agent-templates/transcript-corrector.md`，`materials/raw/` `materials/corrected/` の運用ガイド | 完了 |
| 2 | `agent-templates/note-summarizer.md`，`agent-templates/note-tagger.md`，`list_materials.py`，`skill-templates/propose-articles/` | 完了 |
| 3 | `agent-templates/article-proposer.md`，`agent-templates/article-drafter.md`，`skill-templates/structure-note/`，`skill-templates/writing-style/` のひな形 | 完了 |
| 4 | `.textlintrc.json`，`prh.yml`，`.markdownlint-cli2.yaml` の汎用設定，`agent-templates/draft-reviewer.md`，`skill-templates/review-draft/`，`publish.py` | 完了 |
| 5 | `build_dictionary.py`，月次運用のドキュメント，CI・Skill チューニング | 完了 |
| 6 | `parse_enex.py` の 2 セクション化（`<h1>` 非依存），`scripts/prompt-maker/` の非推奨化，STT パイロットによる `whisper.cpp` 採用判断 | 完了 |
| 7 | `transcribe-audio`・`build_material.py` の導入，`parse_enex.py` の非推奨化（Evernote 廃止・音声直接取り込み経路） | 完了 |

各フェーズは GitHub Issue（`phase-N` ラベル）で管理する．フェーズ間で依存があれば Issue 本文に明記する．

### フェーズ 1 の実装メモ

`scripts/parse_enex.py` は標準ライブラリのみで実装する．サードパーティ依存を導入しない方針は，OSS 利用者が `pip install` 無しで動かせる状態を維持するためである．

#### ストリーミングと base64 の扱い

ENEX は 1 ファイルが数百 MB に達することもある．そのため `xml.etree.ElementTree.iterparse` で `<note>` 単位にストリーミング処理する．各ノート末尾で `clear()` を呼んで子要素を解放する．`<resource><data>` の base64 本体は出力 Markdown へ含めない．ただし iterparse の性質上 end イベント到達時に `<data>` のテキストはメモリへ一度乗る．完全な非読込は `xml.sax` への切替が必要となるが，実 ENEX は 1 ノート 30MB 程度であり実害軽微として現方式を採用する．素材点数または 1 ノートのサイズが想定を超えた場合は SAX 切替を再検討する．

#### 出力ファイル名のサニタイズ

`<YYYY-MM-DD>-<title>.md` 形式とし，以下のサニタイズを順に適用する．

- Unicode 正規化（NFC 固定．OneDrive 同期事故防止）
- Windows 不正文字（`\` `/` `:` `*` `?` `"` `<` `>` `|`）と制御文字をハイフンへ置換
- Windows 予約名（CON / PRN / AUX / NUL / COM1-9 / LPT1-9）はアンダースコアを末尾に付加
- 連続ハイフンと連続空白を 1 つへ圧縮
- 末尾のピリオド・空白・ハイフンを除去
- 最大長 80 文字（多バイト文字を含んでも OneDrive と Git の両方で安全な範囲）
- 同一ファイル名の衝突は連番サフィックス（`-2`，`-3`）で回避

#### Subagent ひな形

`agent-templates/transcript-corrector.md` は frontmatter 付き Markdown で配置する．モデル指定はエイリアス（`sonnet`／`haiku`）で記述し，世代交代に追随する．利用者は Private リポジトリ側 `.claude/agents/` 配下にコピーして使う．固有名詞辞書 `vocabulary.yml` のパスとドメイン固有ルールは利用者が差し込む前提とする．本ひな形には個人色を含めない．

### フェーズ 3 の実装メモ

#### Subagent の分割方針

モード B を `article-proposer`（章立て）と `article-drafter`（本文ドラフト）の 2 Subagent に分割した．理由は 2 つある．第一に，章立てに対する人間の確認ステップを Skill の流れに明示的に挟めるようにするためである．第二に，章立てと本文生成は判断の性質が異なり（構造判断 vs 文体判断），責務の分離が保守性を高めるためである．

#### 章立てファイルの扱い

`article-proposer` の出力は `drafts/<YYYY-MM-DD>-<slug>-outline.md` に書き出す方式とした．メイン会話のみに返す案もあったが，人間が直接編集してから `article-drafter` に渡せる利点を優先した．`outline.md` は `article-drafter` 実行後に人間が任意で削除できる．

#### writing-style Skill の位置づけ

`writing-style` は直接 Subagent を起動しない．`style-profile.md` の参照規約をインターフェース定義として提供する．`article-drafter` などの Subagent がこの規約に従って文体を反映する設計とした．Skill を直接呼び出す利用者には `structure-note` を介した利用を推奨する．

## 🔐 取り扱い方針

本リポジトリは Public であるため，以下を絶対に守る．

- 個人情報・実名・固有名詞辞書・原稿・録音データを含めない（`materials/` 等は `.gitignore` で除外する）
- API キー・トークンを含めない
- 利用者の Private リポジトリの存在を具体名で書かない（「個人化版」や「Private リポジトリ」など汎用呼称を使う）
- `publish.py` には公開フラグを持たせず，AtomPub の draft 指定をハードコードする
- 中央 workflow（`tomio2480/github-workflows`）への変更は別 PR で扱う

## 🔀 個人化版リポジトリとの分離運用

本リポジトリ（Public）は仕組みのみを提供する．生成物・素材・原稿などのデータは個人化版（Private）リポジトリへ集約する．配布方式は複数案を検討した．当面は D2 を採用する．D2 では，個人化版を本リポジトリの兄弟ディレクトリとして clone する．そのうえで CLI を個人化版の作業ディレクトリから呼び出す．

この方式では CLI の出力が個人化版側へ落ちる．そのため固有名詞を含む生成物は Public リポジトリへ混入しない．`session_id` にはイベント名や人名が含まれうるため，出力先の分離が事故防止の要点となる．

呼び出し例を次に示す．兄弟ディレクトリ配置なら相対パスで簡潔に呼び出せる．`../blog-pipeline` は各利用者の環境に合わせて読み替える．

非推奨の `generate_prompts.py` による例を次に示す．出力先が `./{session_id}/` となり，固有名詞を含むディレクトリが生じる代表例のため挙げた．

```bash
cd ../個人化版/prompts
python ../../blog-pipeline/scripts/prompt-maker/generate_prompts.py "session_id"
```

現行の `build_material.py` による推奨例を次に示す．人間メモと文字起こしから 2 セクション素材を生成し，個人化版の `materials/raw/` へ出力する．

```bash
cd ../個人化版
python ../blog-pipeline/scripts/build_material.py \
  --memo ./materials/audio/2026-06-13-録音名.md \
  --transcription ./.scratch/2026-06-13-録音名.txt \
  --output-dir ./materials/raw
```

`build_material.py` や `list_materials.py` など出力を生成するスクリプトにも同じ原則が当てはまる．いずれも個人化版の作業ディレクトリから呼び出し，出力を Private 側へ落とす．

防御線として，本リポジトリの `.gitignore` は先頭が 4 桁数字のトップレベルディレクトリと `drafts/` を除外する．CLI を誤って本リポジトリ内で実行した場合の安全網であり，`materials/` の除外と同じレイヤに位置づける．

パッケージ化（D1）や submodule 方式（D3）への発展は本書では扱わない．

## 📖 用語集

表 2 主要な用語．

| 用語 | 説明 |
|---|---|
| ENEX | Evernote の公式エクスポート形式．XML ベースで，ENML 本文と添付，タグを内包する |
| ENML | Evernote 独自のノート記法．XML ベース |
| Evernote AI | Evernote 内蔵の AI 機能．文字起こしと構造化（要点抽出，補足情報の URL 付与等）を提供．2026-06-12 に利用廃止 |
| transcription-tool | 複数リポジトリで共用する音声文字起こし CLI の配布元．`transcribe-audio` コマンドを提供する |
| transcribe-audio | `transcription-tool` が提供する CLI．録音からプレーンテキストを生成し，`build_material.py` へ渡す |
| whisper.cpp | `transcription-tool` の `transcribe-audio` が内部で使用するローカル音声文字起こしエンジン．`large-v3` モデルと `--prompt` 注入を用いる |
| AtomPub | はてなブログ公式の投稿用 API．WSSE 認証 |
| Subagent | Claude Code が提供する，独立コンテキストで動く別エージェント |
| Skill | Claude Code が提供する，特定タスク用の常設指示と実装 |
| Opus | Claude のフラッグシップモデル．本システムでは司令塔 |
| Sonnet | Claude の中位モデル．本文ドラフトとレビューを担当 |
| Haiku | Claude の軽量モデル．要約とタグ付けを担当 |
| textlint | JavaScript 製の校正ツール．日本語ルール群が豊富 |
| prh | Proofreading Helper．用語ゆれを統一する textlint プラグイン |
| WSSE 認証 | XML を用いた認証方式．はてなブログ AtomPub で使用 |
