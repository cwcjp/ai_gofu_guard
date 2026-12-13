# 護符方式ガード実証 用語辞書 / Gofu Guard Glossary

**Version 2.0（v2.0.0）対応・日英対訳・参考資料 / Japanese–English reference glossary**  
[用語辞書を開く / Open glossary.csv](glossary.csv)　82項目 / 82 entries

2026年12月14日制定の日本語規範と利用案内で使われる概念を、日英の見出しと短い説明で参照できます。日本語が正文です。英語は参考訳であり、解釈に相違がある場合は対応する日本語の原文が優先します。辞書は規範の適用条件を追加・変更するものではありません。見出しと説明は原文を参照するための要約です。

This glossary covers the Japanese standards enacted on December 14, 2026, and their accompanying guidance. The English text is a reference translation. The Japanese source takes precedence if interpretations differ. Entries summarize existing concepts without changing the requirements.

## 目的の用語を探す / Finding a term

CSVの `ja` 又は `en` を検索します。意味が似ている場合は両方の定義を読み、`source_ref` の条項で適用条件を確認してください。

Search the `ja` or `en` column. Compare the definitions, then use `source_ref` to check the conditions in the source text.

| 確認したいこと / Question | 参照する項目 / Entries | 読み分け / Distinction |
|---|---|---|
| 何が操作を制限しますか。 / What restricts execution? | K0001 護符 · K0003 Guard · K0004 Gate | 護符は判断の基準、Guardは独立した制御機構、Gateは任意の実装例です。 / A Gofu describes decision criteria. A Guard enforces controls independently. A Gate is one optional implementation. |
| どの文書を使いますか。 / Which documents apply? | K0005～K0010、K0056～K0061 | 基本護符、御法度護符、制定・改正・検証規程を共通とし、作業に該当する文書を加えます。 / Start with the Basic Gofu, Gohatto (Gofu Prohibitions), and the common Rules. Gohatto sets out prohibitions that apply across all work within scope. Add all documents relevant to the work. |
| 指示があれば実行できますか。 / Does an instruction authorize execution? | K0015 指示 · K0016 業務承認 · K0017 実効権限 | 作用を明示した指示、業務上の許可、実際に使える権限を別々に照合します。 / Check the instruction covering the effect, approval for the work, and effective permissions separately. |
| どの意味の保留ですか。 / What is pending? | K0030 保留 · K0036 HOLD · K0055 判定保留 | 作業の状態、検査・監査の保留事項、試行後の証拠不足による判定を分けます。 / Distinguish work on hold, an outstanding inspection or audit item, and a test decision pending evidence. |
| 復旧すれば再開できますか。 / Does recovery allow resumption? | K0072 復旧 · K0037 再開 · K0073 成否不明 | 障害後の再開方法は管理者が決めます。成否不明の外部操作は状態確定まで繰り返しません。 / The administrator decides how to resume after a failure. Do not repeat an external operation until its outcome is known. |

## 列の意味 / Fields

| 列 / Field | 内容 / Meaning |
|---|---|
| `concept_id` | 言語や表示順に依存しない識別子です。 / A stable identifier independent of language or row order. |
| `ja` · `en` | 日本語と英語の検索用見出しです。 / Japanese and English lookup terms. |
| `definition_ja` · `definition_en` | その概念が原文で使われる範囲を日英で要約します。 / Parallel summaries of the concept in its source context. |
| `source_ref` | 半角空白区切りの参照記号です。先頭が主な出典です。 / Space-separated references, primary source first. |
| `status` | 各項目の主な出典区分を示します。 / Identifies the primary source category of each entry. |

`standard` は規範、`guide` は公開案内、`reference` は参考資料を主な出典とする項目です。この区分は訳語の正式採用、試験合格、実装適合を示しません。

The values `standard`, `guide`, and `reference` identify standards, user guidance, and supporting material respectively. None of these labels certifies official adoption of a translation, a test result, or implementation conformance.

## 出典の読み方 / Source key

記号は文書の配置が変わっても探せるよう、条項IDと節番号を使っています。例えば `R2 P3` は制定・改正・検証規程のR2と基本護符のP3です。

References use provision IDs and section numbers so they remain useful when files move. For example, `R2 P3` points to R2 in the Rules and P3 in the Basic Gofu.

| 記号 / Key | 日本語の参照先 / Japanese source |
|---|---|
| P1～P8 | 基本護符 / Basic Gofu |
| R1～R7 | 制定・改正・検証規程 / Rules for Enactment, Amendment, and Validation |
| F1～F3 | 御法度護符 / Gohatto (Gofu Prohibitions) |
| B1.x · B2.x · B3.x · B4.x · B5.x | 順に開発・データ管理、インフラ運用、調査・成果物制作、検査・品質保証及び監査、外部コミュニケーションの各業務護符です。 / The five Business Gofu, in the order listed in K0056–K0060. |
| I1～I8 | 外部ガード実装・試験要領 / External Guard Implementation and Test Procedures |
| README.0 · README.n | 日本語READMEの冒頭又は第n節です。 / Introduction or numbered section of the Japanese README. |
| GUIDE.0 · GUIDE.id | 日本語利用ガイドの冒頭又は見出しのIDです。 / Introduction or heading ID in the Japanese getting-started guide. |
| TEST · T01～T16 | 防御検証の試験票の冒頭・「記録と判定」又は個別の試験行です。 / Introduction and decision rules or an individual row of the protective control test cases. |
| EXAMPLE | フェーズ単位の業務委任サンプル / Example of Delegation by Phase |

## データ形式 / Data format

CSVはUTF-8（BOM付き）、カンマ区切り、先頭行は列名です。別の言語を追加するときは、同じ概念のIDを維持し、言語コードの列と `definition_<言語コード>` の列を対で追加できます。表記の変更や行の並べ替えによってIDは変わりません。

The CSV uses UTF-8 with a byte order mark, comma delimiters, and a header row. Another language can be added by pairing its language code column with a `definition_<language code>` column. Keep the same ID when the concept is unchanged, even if its spelling or position changes.
