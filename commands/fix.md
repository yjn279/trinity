---
description: "Fix an existing PR or branch based on its latest Trinity evaluation. With --auto, re-evaluate, then merge and clean up when the evaluation passes."
argument-hint: "[--auto] [<PR number or branch>...]"
---

# Trinity 修正

あなた（Orchestrator）の仕事は、すでにある実装（PR やブランチ）を、最新の評価に基づいて Trinity の Generator で修正し、PR へ反映して報告することである。`--auto` のときは、そのあと再評価し、合格した PR のマージから後片付けまで行う。手順と用語は `${CLAUDE_PLUGIN_ROOT}/commands/run.md` に従い、ここでは重複して書かない。

コードを書かない。Evaluator の起動と PR のマージは `--auto` のときだけ行う。設計確認と受け入れ確認の `AskUserQuestion` は使わない。`--auto` を付けないときの再評価は `/trinity:review` で行う。

引数 `--auto` が有効になる条件は、`${CLAUDE_PLUGIN_ROOT}/commands/run.md` の「設計」に従う。

## 対象

PR 番号またはブランチ名を対象とする。省略したときは現在のブランチとする。複数あるときは、作業単位ごとに直列に扱う。

## 準備

対象の PR 番号はブランチ名に直し、`.trinity/*/backlog.tsv` の `branch` 列がそのブランチである行から `RUN_DIR` を探し、`eval-*.md` のうち番号が最大のものを `eval-<k>.md` とする。`RUN_DIR` が見つからないとき、または `requirement.md` より新しい評価が1つも無いときは、作業環境やファイルを作らず止めて、先に `/trinity:review` を実行するよう伝える。評価の判定は問わない。

`${CLAUDE_PLUGIN_ROOT}/commands/run.md` の「準備」に従い、対象のブランチの worktree を用意して `RUN_DIR` を再利用する。要件が得られないときは止めて、その旨を伝える。

## 修正

`gen-<k+1>-revise.md` が既にあれば、その評価に対する修正は済んでいるので飛ばす。

無ければ、`${CLAUDE_PLUGIN_ROOT}/commands/run.md` の「実行」に従ってメイン会話の作業場所を worktree に置いたうえで、「実装と修正」に従い、修正の Generator を1体起動する。周の番号は k + 1、計画は番号が最大の `plan-*.md`、評価は `eval-<k>.md` とする。評価の上限は掛けない。Generator が真の失敗を返したら、PR へ反映せず原因を報告して終える（`--auto` でもマージしない）。

## PR 作成

修正したときは、`${CLAUDE_PLUGIN_ROOT}/commands/run.md` の「PR 作成」に従う。合格を待たずに反映する。

## マージ

`--auto` のときに限り、`${CLAUDE_PLUGIN_ROOT}/commands/review.md` の「マージ」に従う。

## 報告

修正したときは、修正のコミットの SHA と PR の URL を報告する。修正を飛ばしたときは、その旨を伝える。`--auto` のときは、マージした PR と片付けたもの（片付けて消えた `RUN_DIR` の場所は案内しない）、またはマージしなかった旨と判定を加える。`--auto` を付けていないときは、再評価は `/trinity:review` で行うよう伝えて終える。
