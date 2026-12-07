---
name: project-onboarding
description: "新規作成または既存注入で dna_kernel を導入し、overview.md と docs/ja/dna-kernel/（正本）・docs/en/dna-kernel/（英訳）を起点に支援スケルトンを立ち上げる"
targets: ["*"]
---

## 目的

新しいプロジェクトや既存プロジェクトで dna_kernel を使い始めるときに、最初の会話と初期化を迷わせない。
既存構成を壊さず、`overview.md` と `docs/ja/dna-kernel/` を起点に rulesync・uv・ワークスペースを整える。

## 導入プロファイル

導入前に、必要な範囲を次の3つから選ぶ。

- **Rule-only**: `.rulesync/` のルール正本、Rulesync設定・ラッパー、各AIツール向け生成設定
- **Governance**: Rule-only に完了規律、計画検査、査証ログ、`_workingspace/` を追加
- **Full**: Governance に `project-onboarding`、`user-locale`、必要な補助スキル・ツールを追加。`tools/plugins/` の任意機能は標準プロファイル外として個別承認する。

Codex、Claude Code、Cursor、Grok Build等を切り替えるときのルール・完了条件・作業状態の再説明を減らすことが導入効果である。Rulesync 43.20.1の標準targetには `grokcli` があり `.grok/skills/` を生成するが、実際のGrok Buildの読み込みは導入先で確認する。

## 標準読込順

導入依頼を受けたら、次の順で確認する。

1. ルートREADMEまたはユーザーの依頼から、導入目的を確認する。
2. `manifest.md` で構成要素、導入先、プロファイルを確認する。
3. 本スキルで新規作成・既存注入・DNA_KERNEL開発を判定する。
4. `README.md`、`overview.md`、`docs/`、`tools/`、`.rulesync/`、`rulesync.jsonc`、`.gitignore`、`.dna-kernel.local.toml` を確認する。
5. 会話言語の解決結果を確認し、プロジェクト上書きの要否を提示する。
6. 変更予定と選択したプロファイルを提示し、了承を得てから書き込む。

## 適用する場面

- ユーザーが新規プロジェクトへ dna_kernel を導入したいと言ったとき
- ユーザーが既存プロジェクトへ dna_kernel を注入したいと言ったとき
- ルールやスキルはあるが、プロジェクト概要がまだ見当たらないとき
- 「開発を進める際の支援スケルトン」を作る依頼を受けたとき

## 適用しない場面

- dna_kernel 本体を開発・修正しているとき
- ユーザーが明示的に「DNA_KERNEL 開発モード」と言ったとき
- 既存の `overview.md` があり、ユーザーが通常の作業を依頼しているとき

## 最初に判定すること

プロジェクトルートで次を確認する。

- `README.md`
- `overview.md`
- `docs/`
- `tools/`
- `.rulesync/`
- `rulesync.jsonc`
- `.gitignore`

判定:

- `README.md` や既存 docs/tools がある場合は **既存プロジェクト注入モード** として扱う。
- README も概要もなく、空に近い場合は **新規プロジェクト作成モード** として扱う。
- dna_kernel 本体を修正している場合は **DNA_KERNEL 開発モード** として扱う。

## README の扱い

- ルート `README.md` はプロジェクト自身の入口として扱う。
- dna_kernel の詳しい説明は `docs/ja/dna-kernel/`（編集正本）と `docs/en/dna-kernel/`（英訳）へ置く。入口リンクは EN を先に並べる。
- 既存プロジェクトの README を確認なしに移動・上書きしない。
- README が存在しない新規プロジェクトでは、作成するかユーザーに確認する。

## 既存プロジェクト注入モード

既存プロジェクトでは、先に変更予定を提示して了承を得る。

### 注入先ルート

ユーザーが注入先ディレクトリを明示した場合、そのディレクトリを注入先ルートとして扱う。
monorepo の上位ディレクトリや Git ルートへ自動的に広げない。

配置先:

- `.rulesync/`
- `rulesync.jsonc`
- `config/rulesync_toolchain.json`
- `docs/ja/dna-kernel/`
- `docs/en/dna-kernel/`
- `tools/install_rulesync.py`
- `tools/rulesync.py`
- `tools/kernel/`
- `tools/plugins/`（標準プロファイル外の承認済み準拠プラグイン）
- `_workingspace/`

これらは、指定された注入先ルートの配下に置く。

提示する内容:

- 追加または統合するファイル: `.rulesync/`, `rulesync.jsonc`, `config/rulesync_toolchain.json`, `docs/ja/dna-kernel/`, `docs/en/dna-kernel/`, `tools/install_rulesync.py`, `tools/rulesync.py`, `tools/kernel/`
- 個別承認が必要な追加候補: `tools/plugins/`（Rule-only / Governance / Fullの標準範囲外にある準拠プラグイン）
- 追記する可能性があるファイル: `.gitignore`, `pyproject.toml`
- 触らない方針: 既存 `README.md` は上書きしない
- 取り込まない: `images/title.png`（dna_kernel 本体 README 用。注入先では不要）

確認文の例:

```text
指定されたディレクトリを注入先ルートとして扱います。上位の monorepo ルートや Git ルートへは広げません。
README.md は触らず、dna_kernel の説明は docs/ja/dna-kernel/（正本）と docs/en/dna-kernel/（英訳）に追加します。
.rulesync/・rulesync.jsonc・tools/kernel/・_workingspace/・.gitignore の追加または統合を進めてよいですか？
標準プロファイル外の tools/plugins/ も取り込みますか？取り込む場合は、依存性・target・テスト・ロールバックを別途確認します。
```

### 既存リポジトリの棚卸しとインポート統制

既存注入では、対象リポジトリをdna_kernelの導入先として明示的に確定し、dna_kernel主導で調査・計画を行う。導入後の正本は対象リポジトリが所有する。上位monorepoや別のGitルートへ自動的に広げない。

書き込み前に、次の読み取り専用コマンドを対象ルートで実行する。

```bash
uv run python tools/kernel/dna_kernel_import.py preflight <target-root>
uv run python tools/kernel/dna_kernel_import.py inventory <target-root> --format json
uv run python tools/kernel/dna_kernel_import.py plan <target-root> --profile governance --dry-run
```

既存の `AGENTS.md`、`CLAUDE.md`、`.cursor/`、`.claude/` 等は、正本か生成物かを棚卸しして分類する。分類できないものはコピーせず保留する。既存ルール・スキルは、`.rulesync/rules/agents.md` のroute、常時適用、または明示除外のいずれかへ登録し、標準ルールを共有 `AGENTS.md` へ無差別に取り込まない。`targets`、`globs`、`root`、共有入口の所有targetを同時に確認する。

LLMは、採用・統合・参照化・除外・保留の判断理由と、生成物・依存性・テスト・ロールバックへの影響をdry-run結果として提示する。ユーザー承認前は正本、設定、生成物を変更しない。承認後に限り、`backup-before-edit` で退避して最小範囲を注入し、生成・検査・監査を行う。

また、同じ修正や判断が繰り返された場合は、LLMが「この内容をrulesyncのルールまたはスキルへ保存しますか？」と確認する。承認された場合だけ対象側の正本へ保存し、却下・保留なら今回限りとして永続化しない。モデル再訓練や無断の自律変更を「学習」と呼ばない。

インポート完了時は次を実行する。

```bash
uv run python tools/kernel/dna_kernel_import.py verify <target-root>
python tools/rulesync.py generate --dry-run
python tools/rulesync.py generate --check
```

`verify` は、索引網羅率、targetごとのroot所有者、標準ルールの共有入口分離を確認する。実際のAIツールが読み込んだことは、Rulesyncの生成成功とは別の実読込確認として記録する。

了承後の流れ:

1. `docs/ja/dna-kernel/` に説明文書を置き、同パスで `docs/en/dna-kernel/` に英訳を同期する。
2. `.rulesync/` と `rulesync.jsonc` を追加または統合する。
3. `tools/kernel/` に必要なコアツールを置く。承認済みの任意プラグインがある場合だけ `tools/plugins/` に置く。
4. `.gitignore` に rulesync 生成物と `_workingspace/` の扱いを追記する。
5. `python tools/install_rulesync.py` で Rulesync 43.20.1 を取得・検証する。
6. `python tools/rulesync.py generate --dry-run` を実行し、結果を提示する。
7. 了承後に `python tools/rulesync.py generate` と `python tools/rulesync.py generate --check` を実行する。
8. `uv run python tools/kernel/user_prefs.py sync` で会話言語副本を再生成する。
9. 必要なら `overview.md` を作るか確認し、プロジェクト内容を聞く。

## 新規プロジェクト作成モード

### 1. overview.md の有無を確認する

プロジェクトルートで `overview.md` を探す。

存在する場合:

- 内容を読み、プロジェクトの目的・制約・現在地を短く要約する。
- 不足があれば、必要な最小限の質問だけを行う。

存在しない場合:

- `overview.md` を作成するかユーザーに確認する。
- 作成しないと言われた場合は、導入作業を止め、通常の依頼として扱う。

確認文の例:

```text
このプロジェクトには overview.md がまだありません。プロジェクト概要の正本として作成しますか？
```

### 2. rulesync と uv の導入状況を確認する

`overview.md` を作成する了承を得たら、次を確認する。

```bash
python tools/install_rulesync.py
uv --version
```

未導入または実行できないものがある場合は、導入案を提示してから明示了承を得る。

導入案の例:

```text
rulesync または uv が未導入です。初期化に必要なので、こちらで導入してよいですか？
実行予定:
- uv の公式インストーラを実行
- uv run python init.py
- python tools/install_rulesync.py
- python tools/rulesync.py generate --dry-run
- python tools/rulesync.py generate
- python tools/rulesync.py generate --check
- uv run python tools/kernel/user_prefs.py sync
```

### 3. 了承後に自動導入する

ユーザーが明示的に了承したら実行する。

推奨順:

Windows PowerShell:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
uv run python init.py
python tools/install_rulesync.py
python tools/rulesync.py generate --dry-run
python tools/rulesync.py generate
python tools/rulesync.py generate --check
uv run python tools/kernel/user_prefs.py sync
```

macOS / Linux:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
uv run python init.py
python tools/install_rulesync.py
python tools/rulesync.py generate --dry-run
python tools/rulesync.py generate
python tools/rulesync.py generate --check
uv run python tools/kernel/user_prefs.py sync
```

既に導入済みのコマンドは再導入しなくてよい。
uv インストール直後に `uv` が見つからない場合は、PATH 反映のために新しいシェルで再確認する。
実行後は、生成先と終了コードを確認してから次へ進む。

### 4. プロジェクト内容を聞く

導入・初期化が終わってから、どのようなプロジェクトかを聞く。
最初の質問は絞る。

質問例:

```text
このプロジェクトでは、何を作る・進める予定ですか？
分かる範囲で、目的、成果物、守りたい制約を教えてください。
```

必要に応じて追加で聞く項目:

- 成果物の種類
- 想定ユーザーまたは読者
- 使う技術・ツール
- 変更してはいけない制約
- 完了確認の方法

### 5. overview.md を作成する

回答をもとに、`overview.md` を作成する。
初期テンプレート:

```markdown
# Project Overview

## 目的

未定

## 成果物

未定

## 制約

未定

## 作業方針

- 正本を先に更新し、派生物は再生成する。
- ファイル保存と確認が終わるまで完了扱いにしない。

## 完了確認

未定
```

作成後は読み直して保存確認を行い、更新ファイルパスを報告する。

## DNA_KERNEL 開発モード

dna_kernel 本体を直していると判断できる場合は、このスキルの質問フローを使わない。

判断例:

- `.rulesync/` のルールやスキルを修正する依頼
- `README.md` や `manifest.md` の導入説明を直す依頼
- `docs/ja/dna-kernel/` の説明を直す依頼
- `tools/kernel/` や `init.py` を修正する依頼

この場合は、既存ファイルを読んで直接修正し、必要に応じて `python tools/rulesync.py generate --dry-run` または `python tools/rulesync.py generate --check` で確認する。

## 関連

- 概念正本: `rules/concepts.md`（プロジェクト導入モード、DNA_KERNEL 開発モード）
- 承認フロー: `skills/approval-flow/SKILL.md`
- 出力規律: `skills/output-discipline/SKILL.md`
