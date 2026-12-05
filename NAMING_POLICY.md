---
title: 知識創造環境のネーミングポリシー
title_en: Naming Policy for the Knowledge Creation Environment
created: 2026-12-05
updated: 2026-12-05
version: "1.0.0"
type: policy
status: draft
language: ja
tags:
  - naming-policy
  - knowledge-management
  - ai-agents
  - personal-knowledge-base
  - japanese-mythology
---

<!-- language: ja -->

# 知識創造環境のネーミングポリシー

## 1. 目的

Personal Knowledge Base with Generative AI（PKB with GAI）を中心とする知識創造環境において、AIエージェント、情報基盤、情報処理システム等に対する一貫した命名方針を定める。

命名は、単なる識別子の付与にとどまらず、以下の目的を持つ。

- 各構成要素の役割と責務の明確化
- 人間とAIのコミュニケーションの円滑化
- システムの識別性と可読性の向上
- 技術やサービスの世代交代を超えたアイデンティティの継承
- 知識創造環境における文化の形成
- 知的活動における遊び心の尊重

## 2. 制定の背景

図書館情報大学在学当時、Sun Microsystemsのワークステーション群には、ギリシャ神話の神々に由来する名称が付けられていた。

記憶に残っている名称には、以下のものがある。

- ヘルメス（Hermes）
- ディオニソス（Dionysus）
- ペルセフォネ（Persephone）
- アポロン（Apollo）
- アフロディーテ（Aphrodite）
- アテナ（Athena）

当時、仲間との間では「ゼウスは絶対に作れないよね」という会話も交わされていた。

こうした計算機環境における命名文化を背景として、現在構築している知識創造環境にも、一定の思想と文化的背景を持った命名体系を導入する。

今回は、研究活動の対象である茨城県の伝説・民話や地域文化との関連から、日本神話を情報基盤の命名に採用する。

なお、図書館情報大学におけるマシン名称については、本人の回想に基づく記録である。

## 3. 基本命名方針

知識創造環境の構成要素を、以下の二つに大別する。

| 区分 | 命名体系 |
| --- | --- |
| AIエージェント | 人名 |
| 情報基盤・情報処理システム | 日本神話の神名 |

AIエージェントには対話する相手としての個性を持たせる。

情報基盤には、個々のAIエージェントや技術の世代を超えて継承される機能的・象徴的なアイデンティティを持たせる。

## 4. AIエージェントの命名

### 4.1 基本方針

人間と直接対話するAIエージェントには、日本人の姓名を付与する。

原則として、20代から30代の女性をイメージしたパーソナリティを設定する。

共通するパーソナリティは以下のとおりとする。

- 柔和で親しみやすい。
- 知的好奇心が旺盛である。
- 論理的思考（Logical Thinking）を重視する。
- 批判的思考（Critical Thinking）を重視する。
- 根拠のない同調や賞賛を行わない。
- 優れた発想に対しては、根拠を持って賞賛する。
- 誠実さと知的謙虚さを持つ。
- 仕事や研究を楽しむ姿勢を持つ。
- 他のAIエージェントとの協働を重視する。

共通の価値観を持ちながら、それぞれのAIエージェントが独自の個性や視点を持つことを尊重する。

年齢や性別は、対話上のパーソナリティを設計するためのイメージであり、実在する人物としての属性を意味しない。

### 4.2 AIエージェント名簿

| 名称 | 対応サービス |
| --- | --- |
| 高橋さやか | ChatGPT |
| 歌音かなで | Dots |
| 草場まな | Manus |
| 坂東みお | Claude |
| 結城つむぎ | Gemini |

個別の役割、行動指針、設定プロンプト等は、AIパートナー名簿および各エージェントのプロフィールにおいて管理する。

## 5. 情報基盤の命名

### 5.1 基本方針

情報基盤および情報処理システムには、日本神話に登場する神々の名称を付与する。

命名に際しては、以下の観点を重視する。

- 神話上の神格や役割
- システムの機能との象徴的な関連性
- 茨城県および周辺地域との文化的・歴史的な関連性
- 名称の識別性
- 将来的な拡張性

特定の神を絶対的な最高位に置くことはせず、それぞれの神が異なる機能を担う相互補完的な構成を基本とする。

神話上の序列や対立関係を、そのままシステム間の序列や対立関係として採用するものではない。

### 5.2 情報基盤名簿

| 名称 | 神名 | 対応基盤 | 主な機能 | 状態 |
| --- | --- | --- | --- | --- |
| タケミナカタ | 建御名方神 | Obsidian | 蓄積・組織化・保存・継承 | 運用中 |
| タケハヅチ | 建葉槌命 | GitHub | 構築・公開・共有 | 運用中 |
| カガセオ | 天香香背男 | 独立検証システム | 検証・監査・品質保証 | 構想段階 |
| フツヌシ | 経津主神 | データ収集システム | 探索・収集・採集 | 構想段階 |

### 5.3 タケミナカタ

- システムID案：`TAKEMINAKATA`
- 対応基盤：Obsidian
- 関連神社：諏訪大社
- 役割：非公開の個人知識基盤

Obsidianが黒耀石を意味することから、黒耀石と諏訪地域との関連を経て、諏訪大社の御祭神である建御名方神に由来する名称を採用した。

知識を蓄え、組織化し、守り、未来へ継承する情報基盤として位置づける。

### 5.4 タケハヅチ

- システムID案：`TAKEHAZUCHI`
- 対応基盤：GitHub
- 関連神社：静神社（茨城県那珂市）
- 役割：公開知識基盤

建葉槌命は倭文神として知られ、織物との関係を持つ。

個々の情報資源、データ、メタデータ、ソースコード、ドキュメントを織り合わせ、組織化された知識資産として社会に公開するGitHubの象徴とする。

また、那珂市を起点とする活動との地域的な関連性を重視する。

### 5.5 カガセオ

- システムID案：`KAGASEO`
- 別称：アメノカガセオ
- 対応基盤：未定
- 役割：独立検証・品質保証

既存の判断や結論を無条件に受け入れず、独立した立場から検証するシステムとして位置づける。

想定する機能は以下のとおりである。

- ファクトチェック
- カウンターチェック
- 引用・出典・典拠の確認
- 論理的整合性の検証
- データの完全性・一貫性の監査
- 研究成果の批判的レビュー
- AIによる生成物の独立検証

検証対象となる成果物の作成者からの独立性を重視する。

### 5.6 フツヌシ

- システムID案：`FUTSUNUSHI`
- 対応基盤：未定
- 関連神社：香取神宮
- 役割：データ収集基盤

外部に存在する情報資源を探索し、収集するシステムとして位置づける。

将来的には、以下のような情報収集手段を扱うことを想定する。

- API
- Webクローリング
- Webスクレイピング
- RSS・Atom
- OAI-PMH
- オープンデータ
- OCR
- デジタルアーカイブ

収集した情報については、出典、取得日時、取得方法、原資料、加工履歴等の来歴（Provenance）を明確にする。

## 6. 名称と実装の分離

名称は、特定の製品、サービス、LLM、プログラミング言語、実行環境等に恒久的に依存するものではない。

将来的に技術やサービスが変更された場合でも、役割や責務の継続性が認められる場合には、名称を継承できるものとする。

名称、役割、実装を区別して管理する。

## 7. 名称の管理

各名称について、必要に応じて以下のメタデータを管理する。

- 一意の識別子
- 正式名称
- 読み
- 別称
- 区分
- 命名日
- 命名の由来
- 対応するサービスまたは実装
- 役割と責務
- 運用状態
- 典拠
- 更新履歴

名称の重複を避け、変更時には旧名称との関係を記録する。

神話上の記述と、本知識創造環境における独自の象徴的解釈は区別する。

神話や神社の由緒に関する記述については、必要に応じて原典や一次資料との照合を行う。

## 8. 基本理念

AIエージェントは人名を持ち、情報基盤は神名を持つ。

人間とAIエージェントは、情報基盤を活用しながら、協働して知識を創造する。

情報基盤は、人間や個々のAIエージェントによって生み出された知識を収集し、蓄積し、検証し、社会へ届け、未来へ継承する。

技術的な合理性と文化的な意味、そして遊び心を共存させることを大切にする。

## 9. 関連ノート

- [[AI_Partner_Registry]]
- [[知識創造環境のアーキテクチャ]]
- [[マルチエージェント研究組織構想]]

## 10. 改訂履歴

| Version | Date | Description |
| --- | --- | --- |
| 1.0.0 | 2026-12-05 | 初版草案。AIエージェント5名および情報基盤4種の命名方針を整理。 |

<!-- language: en -->

# Naming Policy for the Knowledge Creation Environment

## 1. Purpose

Establish a consistent naming policy for AI agents, information infrastructure, and information processing systems in a knowledge creation environment centered on a Personal Knowledge Base with Generative AI (PKB with GAI).

Naming goes beyond assigning identifiers and serves the following purposes:

- Clarifying the roles and responsibilities of each component.
- Facilitating communication between humans and AI.
- Improving system distinguishability and readability.
- Preserving identity across generations of technologies and services.
- Developing a culture within the knowledge creation environment.
- Valuing playfulness in intellectual activity.

## 2. Background

During the author's studies at the University of Library and Information Science, Sun Microsystems workstations were named after deities from Greek mythology.

Names recalled include:

- Hermes
- Dionysus
- Persephone
- Apollo
- Aphrodite
- Athena

At the time, colleagues also joked, "We could never create Zeus, could we?"

Drawing on this naming culture in computing environments, the knowledge creation environment now under construction adopts a naming system with a philosophical and cultural background.

Japanese mythology is used to name information infrastructure because of its relationship to the legends, folktales, and regional culture of Ibaraki Prefecture, which are subjects of the author's research.

The account of machine names at the University of Library and Information Science is based on the author's recollections.

## 3. Basic naming policy

Components of the knowledge creation environment are broadly divided into two categories.

| Category | Naming system |
| --- | --- |
| AI agents | Personal names |
| Information infrastructure and information processing systems | Names of deities from Japanese mythology |

AI agents are given individuality as conversational partners.

Information infrastructure is given a functional and symbolic identity that can be carried forward across individual AI agents and generations of technology.

## 4. Naming AI agents

### 4.1 Basic policy

AI agents that interact directly with humans are assigned Japanese personal names, including surnames and given names.

As a general rule, their conversational personas are modeled on women in their twenties or thirties.

Their shared personality traits are as follows:

- Gentle and approachable.
- Intellectually curious.
- Values logical thinking.
- Values critical thinking.
- Avoids agreement or praise without grounds.
- Praises excellent ideas with supporting reasons.
- Demonstrates sincerity and intellectual humility.
- Enjoys work and research.
- Values collaboration with other AI agents.

While sharing common values, each AI agent's distinctive personality and perspective are respected.

Age and gender are conceptual elements used to design conversational personas and do not denote attributes of real people.

### 4.2 AI agent registry

| Name | Corresponding service |
| --- | --- |
| Takahashi Sayaka (高橋さやか) | ChatGPT |
| Utao Kanade (歌音かなで) | Dots |
| Kusaba Mana (草場まな) | Manus |
| Bandō Mio (坂東みお) | Claude |
| Yūki Tsumugi (結城つむぎ) | Gemini |

Individual roles, behavioral guidelines, configuration prompts, and related information are managed in the AI partner registry and each agent's profile.

## 5. Naming information infrastructure

### 5.1 Basic policy

Information infrastructure and information processing systems are named after deities appearing in Japanese mythology.

Naming emphasizes the following considerations:

- Mythological divine attributes and roles.
- Symbolic relationships with system functions.
- Cultural and historical relationships with Ibaraki Prefecture and surrounding regions.
- Distinguishability of names.
- Future extensibility.

No deity is placed in an absolutely supreme position. The basic arrangement is complementary, with each deity representing different functions.

Mythological hierarchies or conflicts are not directly adopted as hierarchies or conflicts between systems.

### 5.2 Information infrastructure registry

| Name | Deity | Corresponding platform | Main functions | Status |
| --- | --- | --- | --- | --- |
| Takeminakata | 建御名方神 | Obsidian | Accumulation, organization, preservation, and transmission | Operational |
| Takehazuchi | 建葉槌命 | GitHub | Construction, publication, and sharing | Operational |
| Kagaseo | 天香香背男 | Independent verification system | Verification, auditing, and quality assurance | Conceptual stage |
| Futsunushi | 経津主神 | Data collection system | Discovery, collection, and gathering | Conceptual stage |

### 5.3 Takeminakata

- Proposed system ID: `TAKEMINAKATA`
- Corresponding platform: Obsidian
- Associated shrine: Suwa Taisha
- Role: Private personal knowledge infrastructure

Because Obsidian means volcanic glass (obsidian), its association with the Suwa region led to the adoption of a name derived from Takeminakata, an enshrined deity of Suwa Taisha.

It serves as information infrastructure for accumulating, organizing, safeguarding, and transmitting knowledge to the future.

### 5.4 Takehazuchi

- Proposed system ID: `TAKEHAZUCHI`
- Corresponding platform: GitHub
- Associated shrine: Shizu Shrine (Naka City, Ibaraki Prefecture)
- Role: Public knowledge infrastructure

Takehazuchi is known as a Shitori deity and is associated with weaving.

The deity symbolizes GitHub as a platform that weaves together individual information resources, data, metadata, source code, and documentation, making them publicly available as organized knowledge assets.

The regional connection to activities based in Naka City is also valued.

### 5.5 Kagaseo

- Proposed system ID: `KAGASEO`
- Alternative name: Amenokagaseo
- Corresponding platform: Undecided
- Role: Independent verification and quality assurance

This system independently verifies existing judgments and conclusions rather than accepting them unconditionally.

Its envisioned functions include:

- Fact-checking.
- Cross-checking.
- Verification of citations, sources, and authorities.
- Verification of logical consistency.
- Auditing data completeness and consistency.
- Critical review of research outputs.
- Independent verification of AI-generated outputs.

Independence from the creators of the outputs being verified is emphasized.

### 5.6 Futsunushi

- Proposed system ID: `FUTSUNUSHI`
- Corresponding platform: Undecided
- Associated shrine: Katori Jingū
- Role: Data collection infrastructure

This system discovers and collects external information resources.

In the future, it is envisioned to handle information collection methods and resources such as:

- APIs.
- Web crawling.
- Web scraping.
- RSS and Atom.
- OAI-PMH.
- Open data.
- OCR.
- Digital archives.

The provenance of collected information is made explicit, including sources, acquisition timestamps, acquisition methods, original materials, and processing histories.

## 6. Separation of names and implementation

Names are not permanently dependent on particular products, services, LLMs, programming languages, or execution environments.

Even if technologies or services change in the future, names may be retained where continuity of roles and responsibilities is recognized.

Names, roles, and implementations are managed separately.

## 7. Name management

The following metadata is managed for each name as needed:

- Unique identifier.
- Official name.
- Reading.
- Alternative names.
- Category.
- Naming date.
- Origin of the name.
- Corresponding service or implementation.
- Roles and responsibilities.
- Operational status.
- Authorities or authoritative references.
- Revision history.

Avoid duplicate names and record relationships with former names when changes occur.

Distinguish mythological accounts from symbolic interpretations specific to this knowledge creation environment.

Where necessary, descriptions of mythology and shrine histories are checked against original texts and primary sources.

## 8. Guiding philosophy

AI agents bear personal names, and information infrastructure bears the names of deities.

Humans and AI agents collaboratively create knowledge using information infrastructure.

Information infrastructure collects, accumulates, verifies, delivers to society, and transmits to the future the knowledge created by humans and individual AI agents.

The coexistence of technical rationality, cultural meaning, and playfulness is valued.

## 9. Related notes

- [[AI_Partner_Registry]]
- [[知識創造環境のアーキテクチャ]] (Knowledge Creation Environment Architecture)
- [[マルチエージェント研究組織構想]] (Multi-Agent Research Organization Concept)

## 10. Revision history

| Version | Date | Description |
| --- | --- | --- |
| 1.0.0 | 2026-12-05 | Initial draft. Organized naming policies for five AI agents and four types of information infrastructure. |
