# gate-target

[aidd](https://github.com/chun-mura/aidd) の保証の参照構成 (`docs/assurance/release-gate.md`・`docs/assurance/evidence.md`) を、実際の GitHub で実測するためのリポジトリ。

- 置いているのは架空のデータだけ (架空の経費精算 API の受け入れ基準と実装)。実在の組織・人物・資格情報は含まない
- このリポジトリは検証の対象: 受け入れ基準 (`assurance/acceptance/`) と実装 (`src/app.py`)。検証と署名の workflow は [gate-policy](https://github.com/aidd-assurance-lab/gate-policy) にある
- 実測が終わったらアーカイブする。結果は aidd の issue #230 と上の2つの文書に書く
