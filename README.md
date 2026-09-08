# design-review

設計と実装のレビュー基準をまとめたエージェント用スキルです。
コードレビュー、設計相談、リファクタリング、抽象化や外部依存の是非を判断するときに使います。

## 何を見るか

利用者に約束する挙動と品質を守りながら、人間が理解・変更・保守できる設計を選びます。
性能・資源制約・互換性など、変更に関係する条件を確認したうえで、
構造の単純さ、判断と資源の所有者、検証の境界、復旧動作、テスト、外部依存を評価します。

判断基準の正本は [SKILL.md](SKILL.md) です。
問題と重要な未確認事項を中心に報告し、確認した範囲と判断できていない範囲を区別します。

## 証拠のない指摘を作らない

指摘は、確認した要件・コード・データ・測定結果に基づけ、具体的な影響と修正方針を示します。
実測とコードからの論証を認め、未確認の仮説とは区別します。
詳しくは [Finding の証拠](SKILL.md#finding-の証拠) と
[出力フォーマット](SKILL.md#出力フォーマット) を参照してください。

## 使い方

`SKILL.md` は Claude Code、Codex、opencode が共通して読める形式です。
各ツールのスキル探索先へ、このリポジトリを置くか symlink します。

```
~/.claude/skills/design-review/SKILL.md
~/.codex/skills/design-review/SKILL.md
~/.config/opencode/skills/design-review/SKILL.md
```

## 関連するスキル

このスキルは単独で使えます。変更に伴う文書の更新・整理には `doc-discipline`、日本語の説明文の作成・推敲には `japanese-technical-writing` を必要に応じて併用してください。

- [doc-discipline](https://github.com/libratechw/doc-discipline) — プロジェクト文書の規律。どの文書が何を持ち、いつ消すか
- [japanese-technical-writing](https://github.com/libratechw/japanese-technical-writing) — 日本語実用文の書き方

## 貢献

規則の追加や修正の提案を歓迎します。

提案には、判断を改善できる具体的な事例や、要件・コードに基づく根拠を添えてください。
現在の規則で防げているなら、追加せずに済みます。

## ライセンス

[CC0 1.0](LICENSE) で公開します。
