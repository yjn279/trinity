# Trinity

Trinity は、要件を渡すと計画・実装・評価を繰り返して Pull Request に仕上げる、長時間タスク向けの Claude Code プラグインである。すでにある PR やブランチに、評価だけ、評価に基づく修正だけ、またはその両方を当てることもできる。導入するだけで設定なしに使える。あなたがすることは2つだけで、最初に設計の確認へ答えることと、最後にどの PR を受け入れるかを選ぶことである。その間は人手なしで走り切る。`--auto` を付ければ最後の選択も省き、マージと後片付けまで任せられる。実装するかが決まっていない要件は、`/trinity:plan` で先に計画だけを立てて確かめられる。

## 導入

Claude Code で次を実行する。

```shell
/plugin marketplace add yjn279/trinity
/plugin install trinity@yjn279
```

`git` が PATH にあること。依存する [git-flow スキル](https://github.com/yjn279/.claude/tree/main/skills/git-flow)と [product-management スキル](https://github.com/yjn279/.claude/tree/main/skills/product-management)は、未導入でも起動時に自動でセットアップされる（`~/.claude` への変更を含む）。

人手なしで走り切るには、確認を挟まない権限モード（auto など）で Claude Code を起動する。サブエージェントは起動元の会話の権限モードを引き継ぐ。

## 使い方

要件は自由形式の文でも Issue 番号でもよい。

```shell
/trinity:run ユーザー設定ページにテーマトグルを追加する。
/trinity:run #12 #15 #20
/trinity:run #12 --auto
```

実装するかが決まっていない要件には、同じ引数を受け取る `/trinity:plan` を使う。計画を書くところまでを行い、計画の要点を示して作業単位ごとに実装に進むかを問う。実装に進むと選べば、書いた計画のまま実装から PR まで続く。やらないと選べば、作った環境を片付けて計画の要点を報告する。

```shell
/trinity:plan #12
```

`--auto` は、受け入れ確認なしで合格した PR をすべてマージして後片付けまで行う指定である。`/trinity:review`・`/trinity:fix` にも付けられる。マージは取り消せないため、起動時にあなた自身が書いた `--auto` だけを有効とする。

すでにある PR やブランチには、次の2つのコマンドを使う。対象は PR 番号またはブランチ名で、省略すると現在のブランチになる。`/trinity:review` は文を添えると追加の要件になる。

```shell
/trinity:review #30
/trinity:fix #30
/trinity:review #30 --fix
/trinity:review #30 --fix --auto
```

`/trinity:review` は、PR の本文と紐づく Issue を要件として、`--fix` を付けない限りコードに触れずに評価だけを1回行い、判定と指摘を報告する。このときは評価の上限（5つ）は掛からない。`--fix` を付けると、評価が `PASS` になるまで修正と評価を繰り返し、PR へ反映する。`/trinity:fix` は、新しく評価せずに最新の評価から同じ繰り返しを行う。評価が無いときは、先に `/trinity:review` を実行する。どちらも上限は `/trinity:run` と同じく、いまの要件に対する評価5つで、達するか Generator が失敗したら、`--auto` でもマージせずに止まる。`--auto` を付けると、`PASS` なら PR をマージして後片付けまで行う（`PASS` でないとき、マージの時点で PR が無いときはマージしない）。PR が無いブランチは、繰り返しでコミットが進んだときに限り PR が作られる。同じブランチなら `/trinity:run`・`/trinity:plan` を含めて作業の記録を共有するので、続けて使える。

起動すると、作業単位ごとにブランチと作業用の複製フォルダ（worktree）を切り、1本ずつ直列に処理して独立した PR を作る。使用量上限や障害で途中停止しても、再度起動すれば完了済みの工程を飛ばして続きから再開する。仕上がった PR は提示され、選んだもの（`--auto` のときは合格したすべて）がマージされ、マージされた作業単位の環境は自動で片付く。選ばなかった PR は環境ごと残るほか、修正要望を添えてその場で作り直させることもできる。

## 仕組み

計画・実装・評価を1つの文脈に同居させると、文脈が膨らむほど計画が実装の都合で書き換わり、評価者が自分の作品に甘くなる。Trinity は役割を分けることでこの失敗を防ぐ。

役割は3つである。Orchestrator は `/trinity:run`・`/trinity:plan`・`/trinity:review`・`/trinity:fix` を受け取ったメイン会話の Claude 自身で、Generator と Evaluator を固有の指示と新鮮な文脈を持つサブエージェントとして起動する。Orchestrator は計画するがコードは書かない。Evaluator は書き込み系ツールもサブエージェントを起動する手段も持たず、差分も検証も自分で再導出する。状態はすべて `RUN_DIR` のファイルに置く。

| 役割 | モデル | 担当 |
| :-- | :-- | :-- |
| Orchestrator | メイン会話 | 要件の解釈・取り組む価値の判断・計画（評価観点を含む）・設計の確定・サブエージェントの起動と判定の集約・再計画・PR 作成・受け入れ確認・後片付け |
| Generator | sonnet | 計画のタスクを worktree の中で実装し、検証を通してコミットする。最後の Generator はブランチ全体の差分にツール（`/code-review --fix`・`/simplify`・`/markdown`）もかける |
| Evaluator | sonnet | 割り当てられた1つの評価観点で、デフォルトブランチとのブランチ全体の差分を独立に判定する |

## 流れ

作業単位ごとに、Orchestrator が取り組む価値を判断してから収束ループを直接回す。実装しないと決めたら変更案の報告で終わり、実装するなら計画へ進む。評価は観点ごとに並列で行う。

```mermaid
flowchart LR
  requirement[要件] --> judge[価値判断]
  judge -->|実装しない| report[報告]
  judge -->|実装する| plan
  subgraph loop[収束ループ]
    direction TB
    plan[計画] --> generate[実装]
    generate --> evaluate[並列評価]
    evaluate -->|再計画| plan
    evaluate -->|修正| generate
  end
  evaluate -->|合格| pullRequest[PR]
```

判定は3値で、最も厳しいものを採る。

| 判定 | 動作 |
| :-- | :-- |
| `PASS` | すべての観点を満たす。ループを離脱して PR 作成へ進む |
| `NEEDS_REVISION` | 計画・要件が誤っている。Orchestrator がユーザーに問わず再計画する |
| `FAIL` | 計画は妥当。既存計画の範囲内で Generator が修正する |

## 記録

役割の間で受け渡す記録の型とつながりを次に示す。Evaluator は基準ごとに結果を出し、判定は結果から決まる（原因が「計画」の `FAIL` があれば `NEEDS_REVISION`、それ以外の `FAIL` があれば `FAIL`、無ければ `PASS`）。基準に番号があるので、前回の `FAIL` は同じ番号で判定し直される。

```mermaid
classDiagram
  direction LR
  class Requirement["要件"] {
    本文
    修正要望
  }
  class Plan["計画"] {
    周
    価値判断
    解釈と理由
  }
  class Task["タスク"] {
    番号 T
    概要
    触れるファイル
  }
  class Criterion["基準"] {
    番号 C
    観点
    判定できる1文
  }
  class Record["実装記録"] {
    SHA または 変更不要
    根拠
  }
  class Evaluation["評価"] {
    判定
    評価した SHA
  }
  class Result["結果"] {
    PASS または FAIL
    原因 実装 または 計画
    根拠 path:line
  }
  Plan --> Requirement : 解釈する
  Plan *-- Task
  Plan *-- Criterion
  Record --> Task : 実装する
  Record ..> Criterion : 修正で直す
  Evaluation *-- Result
  Result --> Criterion : 判定する
```

## 仕様

確定している仕様を以下に示す。ここに無いものは実装の裁量である。

| 仕様 | 内容 |
| :-- | :-- |
| 処理フロー | Orchestrator が計画し、Generator と Evaluator をサブエージェントとして起動して、1つの収束ループを回す。いまの要件に対する評価が5つに達しても合格しない作業単位は止める |
| 取り組む価値の判断 | 計画の段で `product-management` スキルを適用し、既存機能の活用・設定・運用・ドキュメント・原因となる機能の削除といった実装しない解決や、複数の課題をまとめて解く根本対応を検討して、「実装しない／根本対応に組み替える／要求どおり実装する」を判断する。実装しないなら変更案を報告して終える。ユーザーの判断が要るときは、最初の設計確認に含める |
| 評価観点 | 常設の「要件適合」（受け入れ基準を満たすか）と「価値」（変更の価値を利用者視点の1文で説明できるか、要素や分岐が増えていないか、要件や計画そのものが正しいか）に、実装対象に応じた観点（安全性・アクセシビリティ・見た目・性能・互換性・文書の整合・デザインの美・コードの美など）を加える。基準は番号を振って計画に書き、1つずつ PASS / FAIL で判定する。観点は計画ごとに固定し、変わるのは再計画のときだけ。観点ごとに Evaluator を1体ずつ並列に起動し、最も厳しい判定を採る |
| worktree 実行 | 作業は `git-flow` スキルで切り出した worktree の中で行う。複数の作業単位は直列に実行する |
| 確認 | 設計は起動時に Orchestrator が `AskUserQuestion` で確定する。実行中はユーザーに確認しない。受け入れは最後に確認する（`--auto` のときは確認しない）。`/trinity:plan` は、計画を書き終えたあとに実装に進むかも確認する |
| サブエージェント起動 | Generator はタスクごとに直列に、Evaluator は観点ごとに並列に起動する。役割の制限はエージェント定義のツール指定で表し、Evaluator は書き込み系ツールもサブエージェントを起動する手段も持たない。`/code-review --fix`・`/simplify`・`/markdown` は、各周で最後に起動される Generator（計画の最終タスクと修正）だけが、デフォルトブランチとのブランチ全体の差分にかけ、計画に反する修正は採らない |
| 柔軟性 | 複数 Issue・単発 Issue・Issue でないタスク・実施後の修正のいずれにも対応する |
| 既存の PR・ブランチ | `/trinity:review` と `/trinity:fix` は、そのブランチを worktree に切り出し、PR の本文と紐づく Issue を要件とする（`/trinity:review` では起動時の文も追加の要件に加える）。作業の記録（`RUN_DIR`）は `backlog.tsv` の `branch` 列から引いて再利用する。`/trinity:review` は評価を `eval-<k+1>.md` に保存する。`--fix` のときはそのあとで、`/trinity:fix` は新しく評価せずに最新の評価から、処理フローと同じ収束ループで、`PASS` になるか、上限か Generator の失敗で止まるまで修正と評価を繰り返し、止まったときは `--auto` でもマージしない。どちらも `--auto` のときは、`PASS` でマージの時点で PR があれば、その PR をマージして後片付けまで行う。コミットが進んだときの PR は、無ければ作り、あれば追加 push して変更点をコメントする。`/trinity:run`・`/trinity:plan` も同じ扱いで既存のブランチを対象にできる |
| PR マージ | Git Issue が提示された場合は Issue ごとに独立した PR を作成し、`AskUserQuestion` で提示した候補のうちユーザーが選択したものをマージする。`--auto` のときは、合格した PR すべてを確認なしで squash マージし、失敗した単位は保護ルールを迂回せず残して報告する。`/trinity:review`・`/trinity:fix` の `--auto` は、評価したコミットと PR の先頭が同じときに限ってマージする |
| 課題起票 | 対象リポジトリと Trinity 本体それぞれの改善課題を `AskUserQuestion` で起票提案し、選択された課題を Issue として登録する。`--auto` のときは起票せず、候補を最後の報告に載せる |
| 再開 | 各段は、その出力ファイルが既にあれば飛ばす。中断（使用量上限・レートリミット・障害など）後は再度起動すれば、ファイルから到達点を読み取って続きから再開する。要件より新しい評価だけをいまの要件に対する評価とみなす。合格は、最新の評価が `PASS` で、評価したコミットが worktree の `HEAD` と同じで、その評価が要件より新しいときに限る |
| 後片付け | マージと課題起票の完了後、マージされた作業単位の環境（ブランチ・worktree・実行時に生成されたファイル）をリモートを含めて削除する。マージされなかった単位はすべて残す |

## 開発

規約とファイル構成は [CLAUDE.md](CLAUDE.md) を参照する。

## 参考

- Anthropic「Harness design for long-running apps」 https://www.anthropic.com/engineering/harness-design-long-running-apps
- Qiita「@nogataka 氏の解説記事」 https://qiita.com/nogataka/items/efe8eb9df612d2211221
