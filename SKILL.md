---
name: design-review
description: >-
  設計・実装のレビューと設計判断の基準。コードレビュー、設計相談、
  リファクタリング、抽象化、fallback、防御的検証、複雑化、外部依存、
  over-engineering の是非を判断するときに使う。
  Use when reviewing code or designs, judging abstractions, error handling,
  fallbacks, defensive validation, dependency structure, external dependencies,
  or maintainability.
  Triggers: code review, design review, refactoring, simplify, YAGNI,
  over-engineering, dependency, maintainability.
---

# 設計レビュー

継続的に開発・保守するソフトウェアの設計と実装をレビューする、開発者とエージェント向けの基準。
利用者に約束する挙動と品質を守りながら、概念・相互作用・所有の重複・依存・変更の波及を抑え、
人間が理解・変更・保守できる状態を守る。

特定の architecture や設計パターンを強制しない。
必要な品質を満たす設計同士で単純さを比較し、最も単純で明示的な設計を選ぶ。

## レビューを始める前に

変更が解決する問題と、維持すべき挙動・品質を確認する。
性能、遅延、資源使用量、信頼性、互換性などから、今回の変更に関係する条件を選ぶ。
何を改善し、何を悪化させてはならないか、その条件を満たす根拠は何かを明らかにする。

すべてを数値化する必要はない。ただし、性能改善を主張するなら、変更前後で入力・環境・測定方法をそろえ、
比較対象の実装と実際に試験した成果物を特定する。条件が異なる結果から、変更の効果を断定しない。

合意済みの将来要件は、今回の設計に影響する具体的な制約として扱う。
未確定の構想を、先回りした実装や抽象化の根拠にしない。

続いて「レビューの問い」の全観点を確認し、詳しい判断が必要な箇所だけ「判断基準」を参照する。
互換性や削除・移行を伴う変更では「既存の利用を守る」も確認する。

## レビューの問い

1. 不要な層をたどらずにデータフローと依存方向を説明できるか。
2. 各検証・設定・ドメイン判断に唯一の所有者があり、状態・資源を作成・更新・破棄する責任が明確か。
3. 直すべきエラーを隠している fallback はないか。
4. 検証とエラー処理は不確実な境界にあり、検証済みの状態を信頼できる範囲と期間が明確か。
5. その抽象は、現在実在する差異や change coupling に対応しているか。
6. 必要な品質を保ちながら、不要な概念と相互作用を抑えているか。
7. テストは意味のある挙動を観測し、実装の誤りを検出できる根拠で正しさを判断しているか。
8. 追加・拡張した外部依存は、自前で所有する complexity を、依存が持ち込む integration・update・compatibility・runtime burden より明確に減らしているか。

観点への不適合だけで finding（修正すべき問題の指摘）にせず、具体的な影響を確認する。
根拠の扱いは「Finding の証拠」、報告方法は「出力フォーマット」に従う。

## 判断基準

### 1. 人間が保守できることを優先する

理解しやすく、正しく変更しやすく、長期に保守できることを、
コード量や差分の小ささより優先する。

単純さは行数だけでなく、概念数と概念間の相互作用で判断する。

概念が少なくても、

- 責務が混ざる
- 暗黙の状態共有が増える
- 変更理由が絡み合う
- 変更時に考慮すべき組合せが増える

なら単純とはみなさない。

Single owner does not mean single file.
重要なのは「1つの判断に1つの owner（所有者）」があること。

状態や資源についても、誰が作成・更新・破棄し、誰がいつまで利用できるかを明確にする。
非同期処理では、完了・失敗・中止・対象の切り替えで、その責任と状態がどう変わるかを確認する。
これらを明示するための概念は、必要な複雑さとして評価する。

owner が大きくなった場合でも、
独立して説明できる責務と明確に異なる変更理由が生じたときだけ分割を検討する。
行数が増えただけでは分割理由にしない。

依存方向も単純に保つ。

典型的には、

    CLI / UI
        ↓
    request resolution
        ↓
    domain registry / builder
        ↓
    runtime boundary
        ↓
    external service

のように上位から下位へ流す。

下位の registry / domain / builder が、
上位の CLI・UI・runtime orchestration を知り始めたら警戒する。

必要なのは依存の方向であり、layer の数ではない。

### 2. 現在必要な最も単純な設計を選ぶ

現在確認済みの要件と、現在実在する差異に必要な概念だけを実装する。

「後で必要になるかもしれない」は、新しい abstraction の理由にしない。

特に、現在の要求が必要性を示していない

- framework
- provider
- manager
- plugin system
- DI container
- event bus
- generic factory
- 深い interface hierarchy
- 将来の backend / transport / platform 用 abstraction

を先回りして追加しない。

ただし abstraction 自体を悪とはみなさない。

判断基準は重複回数ではなく change coupling とする。

同じコードが複数箇所に存在するだけでは抽象化しない。
同じ変更理由によって、それらを継続的に同時変更する必要が生じたときに
共通の owner や abstraction を検討する。

「3回書いたから抽象化」のような回数ベースの規則は使わない。

同じ事実を複数箇所で独立して所有しない。

原則:

    one fact → one canonical owner → derived projections

例えば registry が正本なら、CLI choices、capability JSON、UI options は可能な限りそこから derive する。
テストケースの列挙にも正本を使えるが、正しさの期待値については「テストの判断」に従う。

README や Skill が説明目的で値を記載する場合も、
dynamic fact の第二の正本になっていないか確認する。

1つのドメイン変更のたびに、
無関係な複数ファイルへ同じ値を手作業で同期する必要があるなら、
owner duplication または change amplification を疑う。

### 3. エラーを fallback で隠さない

無効な入力・設定・状態を、
もっともらしい別の値や経路へ黙って置き換えない。

正確なエラー文脈を残し、危険な処理を止め、原因を直す。

特に避ける:

- 明示された設定・ID・resource が失敗したとき別候補へ黙って切り替える
- config error や内部失敗を別のもっともらしいエラーへ読み替える
- 複数の設定源を持ち、使えた方を採用する
- broad exception を握りつぶして続行する
- programming error を retry や degraded mode で隠す

一方、仕様として定義された

- retry
- reconnect
- failover
- degraded mode

は正常な製品挙動であり、禁止対象の fallback ではない。

区別の基準は、

「その復旧条件・結果・caller から見た意味を仕様として説明できるか」

とする。

explicit override が指定されている場合、
その override が壊れているからといって default へ黙って戻らない。

`except Exception: pass` は原則禁止する。

例外を無視するなら、

- なぜ無視して安全なのか
- caller が知る必要がない理由
- programming error まで隠さないこと

を具体的に説明できなければならない。

### 4. 検証した条件が有効な範囲で内部を信頼する

本当に不確実なものを境界として扱う。

例:

- user input
- configuration
- filesystem
- network
- device / hardware
- external API
- subprocess
- queue
- persistent data
- public API

これらの境界では、

- 契約の owner が必要な条件を検証する
- エラー文脈を保つ
- 失敗を観測可能にする
- 仕様として定義された復旧だけを行う

契約の owner が検証した後の、同一 repository 内の managed module 間では、
検証した条件が有効な間はその結果を信頼し、同じ policy を防御的に再実装しない。

検証結果を信頼できる範囲と期間を明確にする。
非同期処理、共有状態の変更、資源の解放などで前提が変わる場合は、利用時に必要な条件を確認する。
例えば、処理の開始後に対象が切り替わったなら、完了結果を現在の状態へ適用してよいかを判断する。
これは同じ入力検証の重複ではない。状態を所有する位置で判断し、各所へ同じ policy を複製しない。

「caller が間違えるかもしれない」という理由だけで validation を重ねると、

- policy が重複する
- owner が曖昧になる
- error semantics がずれる
- 本当の障害原因が隠れる

ため避ける。

ただし、その module 自体が trust boundary なら検証する。

例:

- public API
- 他 repository / 他 team からの入口
- security / authorization
- billing / financial decisions
- process / network boundary

`assert` は developer invariant の検出に使う。

外部入力、設定、security、runtime correctness など、
production correctness に必要な validation の代替にはしない。

基本形は、

    external / public boundary
        ↓
    real validation
        ↓
    resolved internal state（検証した条件が有効な間は信頼する）
        ↓
    利用時に前提が変わっていれば、状態の owner が必要な条件を確認する
        ↓
    assert developer invariant when useful

とする。

### 5. 外部依存は total owned complexity で判断する

外部依存を減らすこと自体を目的にしない。
外部依存によって削除できる owned complexity と、
その依存によって新たに所有する integration・update・compatibility・runtime burden を比較する。

自前実装では、コードだけでなく、

- 仕様理解
- edge case
- failure semantics
- tests
- platform 差異
- security / correctness fix
- 変更への追従

を repository 側が所有する。

外部依存では、代わりに

- version / API compatibility
- installation / packaging
- transitive dependencies
- runtime availability
- upstream maintenance / release changes
- license / distribution constraints

を所有する。

行数や dependency 数だけでは判断しない。
比較するのは、今後こちらが所有し続ける concepts・interactions・failure modes・update obligations とする。

外部依存を追加する根拠になりやすいのは、

- 現在の具体的要件を解決する
- stdlib や既存依存で十分に解決できない
- 自前で所有するまとまった非本質的 complexity を削除できる
- project 固有の domain semantics ではなく、汎用的な問題を任せられる
- integration を少数の call site / boundary に局所化できる
- dependency failure を隠さず観測できる
- version・platform・license・upstream maintenance が現在の用途で許容できる

場合とする。

逆に、次だけを理由に依存を追加しない。

- 数十行程度の単純で安定した処理を短くできる
- dependency 導入のために Manager / Adapter / lifecycle / config 等の新概念が増える
- 小さな機能のために大きな transitive dependency tree を持ち込む
- repository 固有の policy や canonical data の第二の owner が生まれる
- 既存依存と機能が重複する
- 「将来使うかもしれない」

external dependency であること自体は validation boundary の根拠にしない。
実際の filesystem・network・process・package metadata 等の不確実な境界で検証し、
managed な呼び出し箇所ごとに同じ validation を重ねない。

## Finding の証拠

finding は、確認した要件・コード・データ・測定結果に基づける。
実際に発生した障害だけでなく、到達可能な実行順序や具体的な入力からの論証も証拠になる。
実測、コードからの論証、未確認の仮説を区別し、障害の発生を待つことを条件にしない。

有効な証拠の例:

- 現在存在する duplication
- ドメインロジックが CLI / UI 固有の処理に依存する結合や、循環依存
- 現在の owner ambiguity
- 現在の hidden fallback
- 現在の boundary violation
- 現在の change amplification
- 現在観測されている maintenance pain
- 確認した要求と実装の不一致
- 到達可能な実行順序による競合や、具体的な入力で満たせない終了条件

次のような仮想的な懸念だけでは finding にしない。

- 「将来この class が大きくなるかもしれない」
- 「将来 backend が増えるかもしれない」
- 「将来 plugin が必要になるかもしれない」
- 「将来 circular dependency になるかもしれない」

将来リスクを指摘する場合も、
現在すでに存在する coupling・duplication・ownership・dependency 等を根拠にする。

証拠のない future concern は補足として述べてもよいが、
修正必須 finding や abstraction 追加の根拠にはしない。

## 既存の利用を守る

削除・統合にも同じ証拠基準を課す。

「現在の consumer が使っていない」は、公開された API・出力・挙動を
削除する証拠にならない。次のどちらかを示す。

- その API が解決していた問題が現在は存在しない、
  または別の owner がその問題を所有していること
- 能力が別の経路で表現できること（具体的な代替の書き方を示す）

どちらも示せないなら、能力を失う breaking change として、その影響を明記する。

代替手段の存在と後方互換性は別に確認する。
同じ能力を新しい API で表現できても、既存の呼び出し方を変更する必要があれば互換性への影響がある。
公開 API の形だけでなく、保存データ、既定動作、エラーや通知の意味についても、変更に関係する契約を確認する。
変更が必要になる利用者と移行方法を示し、互換性を破る判断はプロジェクトの方針に従う。

変更の影響に応じて、段階的に導入できるか、問題が起きたときに戻せるかを確認する。
変更を分ける場合は、途中の状態でも必要な挙動を守れ、各段階を検証・レビューできる単位にする。

## テストの判断

良いテストは、利用者や呼び出し側に意味のある挙動を観測する。
対象は最上位の CLI / API に限らない。内部の計算や状態遷移も、内部手順ではなく満たすべき契約を検証する。

テストケースの列挙を正本から導くことと、正しさの期待値を導くことを区別する。
実装と期待値が同じ誤った計算や値に依存すれば、その誤りは検出できない。
仕様上の既知の結果、独立した参照実装、不変条件など、対象の誤りを検出できる判断根拠を持たせる。
正本との同値性を調べるテストは、投影の整合性を保証するもので、正本自体の正しさを保証するものではない。

ロジックは再現可能なテストで検証し、機器・ブラウザー・外部システム固有の挙動は、
条件を明示した統合テストや実環境試験で補う。
通常のテストを開発者個人の実機サービスや永続状態に依存させない。
実環境を必要とする回帰テストは、必要な環境・入力・実行方法を明示して実行できるようにする。
各テストが保証する範囲を区別し、未実施の実環境試験をロジックのテスト成功で代替したことにしない。

優先する:

- CLI / API contract
- exit code
- machine-readable output
- failure behavior
- canonical source との同値性
- subprocess / process boundary
- temporary filesystem / environment
- network や service を隔離した regression test

避ける:

- private helper の内部手順を固定する
- 実装をそのまま test へ複製する
- production bug を test 側の特例で許容する
- testability のためだけに production code へ専用分岐を増やす

production test hook を追加する前に、
PATH・environment・temporary filesystem・既存 boundary の置換で
外側からテストできないか確認する。

## 出力フォーマット

問題と重要な未確認事項を中心に報告する。全観点の判定表を毎回出す必要はない。
判定表が必要な場合は、各観点を次で区別する。

- 問題なし: 確認した範囲では、具体的な問題を示す根拠がない。
- 問題あり: 根拠と具体的な影響を示せる問題がある。
- 対象外: 今回の変更・レビュー範囲に該当しない。
- 未確認: 判断に必要なコード、仕様、試験結果などを確認できていない。

finding には、読み手が影響と修正を判断できるよう、次を示す。

    Evidence:
    確認した要件、コードやデータフロー、測定結果などの具体的な根拠。

    Condition:
    問題が生じる入力、状態、実行順序や変更作業。

    Impact:
    利用者の挙動・品質、互換性、または保守作業に何が起きるか。
    設計原則との関係は、影響を説明する補助として必要な場合だけ添える。

    Fix:
    原因を所有する位置で問題を解消する変更。
    同じ原因が再発しない範囲までを含め、それ以上は広げない。

    Verification:
    修正を確かめるテスト、比較、契約や所有関係の確認方法。
    実施済みの確認と、必要だが未実施の確認を区別する。

重要な未確認事項には、何が判断できず、何を確認すれば判断できるかを示す。
証拠が足りない事項を、確定した finding や問題なしの判定へ置き換えない。

変更の大きさではなく、原因を所有している場所に届いているかで選ぶ。
差分が小さくても、原因が別の場所に残るなら fix ではない。
逆に、owner を正すために必要な変更は、差分が大きくても縮めない。
一度の変更で扱う範囲は、検証・レビュー・移行が可能かで決める。

例えば設定値が2箇所にある問題に対して、
片方を書き換えて辻褄を合わせても、owner が2つのまま残る。
既存の canonical owner を使えるなら、もう片方はそこから derive する。
既存の所有者を残したまま、新しい窓口を重ねても責務の重複は解消しない。
既存の所有者を廃止して一つへ統合する設計は、新しいクラスの名前ではなく、
判断の所有者と変更の波及がどう変わるかで評価する。

確認した問題の原因に届かない変更や、未確定の構想に備える実装は提案しない。

必要なら優先度として P1 / P2 / P3 を付けてよいが、
詳細な severity taxonomy は作らない。
