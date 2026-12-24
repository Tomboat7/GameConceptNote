# AGENTS.md

既存の README、設計資料、プロジェクト固有の指示を確認したうえで、以下を適用する。

## 用語と情報の扱い

- 「正本」「台帳」を汎用的な呼称として使わない。要件、仕様、設計、データモデル、実際のファイル名やテーブル名など、対象を具体的に書く。
- 用語は文脈に沿った自然で具体的な日本語を第一優先とする。適切な日本語がない場合に限り、Single Source of Truth (SSOT)、source of truth、registry、ledger、inventory、audit log などの原語を使ってよい。機械的な直訳や意味の曖昧な造語を避け、用語だけで運用を定義したことにしない。
- 同じ情報が複数箇所にある場合、編集する対象、更新する担当、生成・同期の方向とタイミング、不整合や削除・競合時の扱い、検証方法を明示する。決まっていない事項は未決定と書き、推測で補わない。
- 名前や文章の変更と、データモデル・API・永続化・生成手順の変更は分ける。既存の意味・動作を守り、変更対象を具体的に確認する。公式名称や引用など、原文を保存すべき場合だけ例外とする。

### 文脈別の表現例（設計方針を決めるテンプレートではない）

- API仕様・コード生成: 「OpenAPI 定義ファイルを編集し、Orval で型とカスタムフックを再生成する。生成ファイルは手編集しない。」 [KINTOテクノロジーズ](https://blog.kinto-technologies.com/posts/2025-12-02-schema-driven-development-with-orval-and-fsd/)
- 同期・競合解決: 「同じ項目の同時編集は、後から到着した書き込みで上書きする（LWW）。失われる編集を許容できるかを確認する。」 [スリーシェイク](https://sreake.com/blog/firestore-conflict-resolution-and-data-model-selection/)
- Inventory（構成を管理する場合）: 「機器一覧」「リソース一覧」「設定変更履歴」を区別する。例えば一覧には機器IDと現在の構成、履歴には変更日時と変更内容を記録する。 [AWS Config](https://docs.aws.amazon.com/ja_jp/config/latest/developerguide/looking-up-discovered-resources.html)
- Audit log（操作の追跡が目的の場合）: 「監査ログ」「操作履歴」。実行者・日時・操作対象・操作内容を記録し、調査時に参照できるようにする。 [ベースマキナ](https://tech.basemachina.jp/entry/audit-log-protocol-buffers-schema)
- Ledger（残高を記録から導出する場合）: 「入出金・支払い履歴」「取引記録」。例えば残高を直接更新せず、増減イベントを記録して合計から算出する。 [カンム](https://tech.kanmu.co.jp/entry/2021/06/29/131649)

上記は公開技術資料を参考にした表現例である。現場固有の名詞・運用・データモデルに合わせ、実際の仕様と異なる例は採用しない。
