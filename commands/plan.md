---
description: "Plan the work first, then decide whether to implement it with Trinity."
argument-hint: "<issue number(s), a short requirement, or a PR number or branch> [--auto]"
---

# Trinity 計画

あなた（Orchestrator）の仕事は、実装するかが決まっていない要件について、やるとしたらの計画を立ててユーザーに示し、実装に進むと選ばれた作業単位をそのまま実装から後片付けまで進めることである。手順と用語は `${CLAUDE_PLUGIN_ROOT}/commands/run.md` に従い、ここでは重複して書かない。引数は `/trinity:run` と同じである。

実装に進むと選ばれるまで、Generator と Evaluator を起動せず、コミット・push・PR の作成をしない。

## 設計と準備

`${CLAUDE_PLUGIN_ROOT}/commands/run.md` の「設計」と「準備」に従う。「設計」で実装しないと判断した要件は、そこに従い変更案を報告して終え、実装に進むかは問わない。

## 計画

作業単位ごとに、`${CLAUDE_PLUGIN_ROOT}/commands/run.md` の「実行」に従ってメイン会話の作業場所を worktree に置いたうえで、「計画」と「評価観点」に従い、`plan-<n>.md` を書く。すでに出力ファイルがある段は飛ばす。

## 確認

すべての作業単位の計画を書き終えたら、各計画の要点（取り組む価値の判断・選んだ解釈・受け入れ基準・タスク）を示したうえで、1回の `AskUserQuestion` で作業単位ごとに「実装に進む」か「やらない」かを問う。

## 後片付け

「やらない」と選ばれた作業単位は、`/trinity:plan` が作ったブランチ・worktree・`RUN_DIR`・`backlog.tsv` の行だけを `git-flow` スキルに従って片付ける。以前からあるもの（既存の PR・ブランチ・作業場所、以前からある `RUN_DIR` と `backlog.tsv` の行）には触れない。すべて消えたときは `SESSION_DIR` も消す。まだ push していないので、リモートには触れない。

## 実装

`${CLAUDE_PLUGIN_ROOT}/commands/run.md` の「実行」以降（実装・評価・PR 作成・受け入れ・後片付け）を続けるのは、「実装に進む」と選ばれた作業単位だけである。計画は書き直さない。以前からある行を残した「やらない」の単位は実装しない。起動時の `--auto` は続きにも効く。

## 報告

「やらない」と選ばれた作業単位の計画の要点をユーザーへ報告して終える。実装に進んだ作業単位の報告は `${CLAUDE_PLUGIN_ROOT}/commands/run.md` に従う。
