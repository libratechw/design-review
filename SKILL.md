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


目的は、コード量そのものではなく、コードベースの成長に伴う


- concept proliferation
- interaction complexity
- owner duplication
- dependency complexity
- change amplification


を抑え、人間が継続して理解・変更・保守できる状態を守ること。


まず「## レビューの問い」を全項目確認し、
判断に迷った場合だけ「## 判断基準」を参照する。


特定の architecture や設計パターンを強制しない。
現在の要求を満たすために必要な、最も単純で明示的な設計を選ぶ。


## レビューの問い


1. 不要な層をたどらずにデータフローと依存方向を説明できるか。
2. 各検証・設定・ドメイン判断に唯一の所有者があり、変更をその所有者から波及させられるか。
3. 直すべきエラーを隠している fallback はないか。
4. 検証とエラー処理が、本当に不確実な外部境界に置かれているか。
5. その抽象は、現在実在する差異や change coupling に対応しているか。
6. 概念または相互作用を 1 つ減らせば、将来の変更が楽にならないか。
7. テストは実装の言い換えではなく、外から意味のある挙動を観測しているか。
8. 追加・拡張した外部依存は、自前で所有する complexity を、依存が持ち込む integration・update・compatibility・runtime burden より明確に減らしているか。


1つでも No があれば、finding には次を示す。


- concrete evidence
- violated principle
- fix（原因の owner に届く変更）


現在観測できない将来の問題だけを根拠に finding を作らない。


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
重要なのは「1つの判断に1つの owner」があること。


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


例えば registry が正本なら、


- CLI choices
- capability JSON
- UI options
- tests


は可能な限りそこから derive する。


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


### 4. 外部境界で一度だけ検証し、内部は信頼する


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


- 一度だけ検証する
- エラー文脈を保つ
- 失敗を観測可能にする
- 仕様として定義された復旧だけを行う


契約の owner が検証した後の、同一 repository 内の managed module 間では、
同じ policy を防御的に再実装しない。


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
    resolved / trusted internal state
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


finding は現在観測できる事実に基づける。


有効な証拠の例:


- 現在存在する duplication
- 現在の dependency inversion / cycle
- 現在の owner ambiguity
- 現在の hidden fallback
- 現在の boundary violation
- 現在の change amplification
- 現在観測されている maintenance pain
- 現在の要求と実装の不一致


次のような仮想的な懸念だけでは finding にしない。


- 「将来この class が大きくなるかもしれない」
- 「将来 backend が増えるかもしれない」
- 「将来 plugin が必要になるかもしれない」
- 「将来 circular dependency になるかもしれない」


将来リスクを指摘する場合も、
現在すでに存在する coupling・duplication・ownership・dependency 等を根拠にする。


証拠のない future concern は補足として述べてもよいが、
修正必須 finding や abstraction 追加の根拠にはしない。


削除・統合にも同じ証拠基準を課す。


「現在の consumer が使っていない」は、公開された API・出力・挙動を
削除する証拠にならない。次のどちらかを示す。


- その API が解決していた問題が現在は存在しない、
  または別の owner がその問題を所有していること
- 能力が別の経路で表現できること（具体的な代替の書き方を示す）


どちらも示せないなら、削除ではなく意図された breaking change として、
失われる能力を明記する。


## テストの判断


良いテストは、externally meaningful behavior を観測する。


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
- repository regression test が実機 service / GPU / filesystem state に依存する
- testability のためだけに production code へ専用分岐を増やす


production test hook を追加する前に、
PATH・environment・temporary filesystem・既存 boundary の置換で
外側からテストできないか確認する。


## 出力フォーマット


レビューでは8項目をそれぞれ Yes / No で判定する。


    1. Data flow / dependency direction: Yes / No
    2. Single owner / change locality: Yes / No
    3. Fallback transparency: Yes / No
    4. Real boundary: Yes / No
    5. Real abstraction / change coupling: Yes / No
    6. Concept / interaction reduction: Yes / No
    7. Behavioral tests: Yes / No
    8. External dependency justification: Yes / No


No の項目には必ず以下を示す。


    Evidence:
    現在のコードやデータフローから確認できる具体的事実。


    Violated principle:
    どの設計原則に反しているか。


    Fix:
    その問題を、原因を所有している位置で解消する変更。
    同じ原因が再発しない範囲までを含め、それ以上は広げない。


変更の大きさではなく、原因を所有している場所に届いているかで選ぶ。


差分が小さくても、原因が別の場所に残るなら fix ではない。
逆に、owner を正すために必要な変更は、差分が大きくても縮めない。


例えば設定値が2箇所にある問題に対して、
片方を書き換えて辻褄を合わせるのは fix ではない（owner が2つのまま残る）。
片方を削除して既存 canonical owner から derive する。
新しい ConfigService / Provider / DI container の導入も fix ではない
（owner が1つ増える）。


現在確認されている問題の原因に届かない変更と、
現在確認されていない問題に備える変更は、どちらも提案しない。


必要なら優先度として P1 / P2 / P3 を付けてよいが、
詳細な severity taxonomy は作らない。