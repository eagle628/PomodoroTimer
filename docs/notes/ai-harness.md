
# Harnessについて

AI駆動開発におけるハーネス（Harness）は、「AI（LLM / エージェント）を安全かつ意図通りに走らせるための外枠・ガードレール・検証環境の総称」らしい。

一応以下があれば動き始めるには十分見たい。

- AI向けルール・制約（指示書）
  - GithubCopilotであれば`copilot-instrucitons.md`
- 薄くかたい設計書
  - `DesignDoc.md`
- 自動検証ループ
  - xUnitなどの単体テストおよびLinterなど
- コンテキストの隔離・制御等

この定義から言えば今までの開発でも十分Harnessがあるといえばある。指示書と、設計書はあるし、LinterはEditorConfigがある。xUnitは最後に書いてはいるが、これは自分の開発スタイルがそれだからではある。実は、Agentを二つ作って、設計書から自動テストを作るAgentと実装するAgentを敵対的に動かせば品質が上がるかも。（このためにはかなり設計書を作りこまないといけない。PublicAPIの定義がいるが）

少なくとも上記の定義は人が開発しやすい体制と何ら変わらないと思われる。AI君は技術的負債を返すことを強制してくると前から感じてはいるが、組織によっては難しそう。そもそも技術的負債より新機能追加とか普通だからなあ。

----

参考になりそうなRepo

- Catalog
  - エージェントハーネスの実装・ツール・ベンチマーク・実践ガイドを300件以上収集したキュレーションリストです。アーキテクチャ、コンテキスト管理、サンドボックス、ガードレールなど9つのカテゴリに分類されています。
    - [Link](https://github.com/Picrew/awesome-agent-harness)
  - 180以上のハーネス関連プロジェクトをスター数やアクティビティ、自律性の度合いでランク付けして比較しているリストです。
    - [Link](https://github.com/ryanalberts/best-of-agent-harnesses)
- コース
  - Learn Harness Engineering のテンプレート集では、AI コーディングエージェントを工程として扱うためのコースがあるみたい
    - [Link](https://walkinglabs.github.io/learn-harness-engineering/ja/)