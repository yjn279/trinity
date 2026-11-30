---
description: "Evaluate an existing PR or branch with Trinity's evaluators. With --fix, also fix it based on the evaluation. With --auto, merge and clean up when the evaluation passes."
argument-hint: "[--fix] [--auto] [<PR number or branch>...] [<additional requirement>]"
---

# Trinity レビュー

あなた（Orchestrator）の仕事は、すでにある実装（PR やブランチ）を Trinity の Evaluator で評価し、結果を報告し、`--fix` のときは修正まで、`--auto` のときは合格した PR のマージから後片付けまで行うことである。手順と用語は `${CLAUDE_PLUGIN_ROOT}/commands/run.md` に従い、ここでは重複して書かない。

コードを書かない。Generator の起動と、コミット・push・PR の作成やコメントは `--fix` のときだけ、PR のマージは `--auto` のときだけ行う。設計確認と受け入れ確認の `AskUserQuestion` も使わない。

引数 `--auto` が有効になる条件と、要件に含めない扱いは、`${CLAUDE_PLUGIN_ROOT}/commands/run.md` の「設計」に従う。

## 対象

PR 番号またはブランチ名を対象とする。省略したときは現在のブランチとする。複数あるときは、作業単位ごとに直列に扱う。

## 準備

`${CLAUDE_PLUGIN_ROOT}/commands/run.md` の「準備」に従い、対象のブランチの worktree・`RUN_DIR`・`requirement.md` を用意する。起動時に添えた文（`--fix`・`--auto` 自体は除く）は追加の要件として、`requirement.md` に追記する。ただし PR が無いブランチで `RUN_DIR` を新しく作ったときは、準備がすでに入れているので追記しない。追記すると、それより古い評価はいまの要件に対する評価とみなされない。要件が得られないときは止めて、その旨を伝える。

## 評価

`RUN_DIR` の `eval-*.md` のうち番号が最大のものを `eval-<k>.md` とし（無ければ k = 0）、`eval-<k+1>.md` に保存する。評価の上限は掛けない。

いまの要件（`requirement.md`）より新しい `plan-*.md` があれば、番号が最大のものをそのまま使う。無ければ `plan-<k+1>.md` を `${CLAUDE_PLUGIN_ROOT}/commands/run.md` の「計画」と「評価観点」に従って書く。ただしタスクは置かず、受け入れ基準と評価観点だけにする。

`${CLAUDE_PLUGIN_ROOT}/commands/run.md` の「実行」に従ってメイン会話の作業場所を worktree に置いたうえで、「評価」に従い、観点ごとに Evaluator を並列に起動して保存する。評価するコミットの SHA は worktree の `HEAD` とする。

## 修正

`--fix` を付けたときに限り、評価を保存したあと、最も厳しい判定が `PASS` でなければ、保存した `eval-<k+1>.md` を最新の評価として（`fix.md` の k は k+1 に読み替える）、`${CLAUDE_PLUGIN_ROOT}/commands/fix.md` の「修正」と「PR 作成」に従って修正して PR へ反映する（準備は済んでいるので重ねない。修正したときに限り、PR が無ければ作る）。`PASS` なら修正しない。修正のあとの再評価は、`--auto` のときだけ次の「マージ」で行う。

## マージ

`--auto` のときに限り、修正のあと、報告の前に行う。`/trinity:fix` の `--auto` もこの段に従う。

1. 最新の評価が記録した SHA が worktree の `HEAD` と違えば（修正でコミットが進んだとき）、「評価」に従い、そのとき最大の番号の次の番号で保存して評価し直す（保存済みの評価は飛ばさない）。
2. 最新の評価の最も厳しい判定が `PASS` で、この時点で PR があれば（この段では PR を作らない）、その PR を、評価したコミットの SHA を `gh pr merge --match-head-commit` に渡して `${CLAUDE_PLUGIN_ROOT}/commands/run.md` の「後片付け」に `--auto` として従い、マージと片付けを行う。PR の先頭が評価したコミットと違うときはマージが失敗するので、保護ルールを迂回せず残して報告する。
3. `PASS` でないとき、またはこの時点で PR が無いとき（修正しておらず、PR の無いブランチ）は、マージせずに報告する。

## 報告

判定と、観点ごとの指摘の要約、`eval-<k+1>.md` の場所をユーザーへ報告して終える。`--fix` で修正したときは、修正のコミットの SHA と PR の URL を加える。`--auto` でマージしたときは、マージした PR と片付けたものを加え、片付けて消えた `RUN_DIR` の場所は案内しない。`--auto` でマージしなかったときは、その旨と判定を伝える。マージしないときは、修正のあとの再評価は `/trinity:review` で、`--fix` を付けていなければ修正は `/trinity:fix` で行うよう伝える。
