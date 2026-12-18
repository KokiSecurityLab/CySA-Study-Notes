# CySA Study Notes #073

## Attribute-Based Access Control — Policy Decision Point Architecture, Attribute Provenance, and Deny-Overrides Policy Combination

### Summary Digest
Role-based access control works while permissions follow job titles, but once a decision depends on data sensitivity, device posture, location, time, and recorded purpose at the same time, NIST SP 800-162 attribute-based access control evaluates those facts at each request instead of multiplying roles nobody can review.

Under CISSP Domain 5, this paper separates enforcement, decision, administration, and attribute supply into the XACML reference components, resolves conflicts and missing attributes to denial, and applies the same model to AI agents acting on a user's behalf.

---
### 1. Role Model Saturation
Symptoms of Authorization Logic Outgrowing Roles:

* **Role Explosion**: Encoding every combination of department, clearance, region, and project as a separate role produces thousands of roles that no reviewer can meaningfully certify, and access creeps as people accumulate them.
* **Context-Blind Decisions**: A role grants the same access from a managed laptop in the office and from an unknown device abroad at 3 a.m., because roles describe who a user is, not the circumstances of the request.
* **Attributes Supplied by the Requester**: Designs that accept attributes such as department or clearance from request headers or client-side tokens the user can influence let a caller simply assert the attributes that grant access.

### 2. Reference Component Separation
PEP, PDP, PAP, and PIP Responsibilities:

* **Policy Enforcement and Decision Points**: The Policy Enforcement Point (PEP) in front of each resource forms an authorization request and blocks it unless it receives an explicit Permit, while the Policy Decision Point (PDP) returns Permit, Deny, NotApplicable, or Indeterminate with obligations such as masking a national ID field. The OpenID AuthZEN Authorization API 1.0, approved as a Final Specification in January 2026, standardizes this PEP-to-PDP exchange so enforcement points and decision services from different vendors can interoperate.
* **Administration, Information, and Attribute Provenance**: The Policy Administration Point (PAP) is the only place policy is authored and versioned, and Policy Information Points (PIPs) retrieve attributes server-side from authoritative sources such as the HR system, the device management platform, and the data classification catalog described in CySA Study Notes #027, so any attribute the requester could set directly is ignored.
* **AI Agents as Subjects**: When an AI agent acts for a user, the request carries attributes of both the agent and the delegating user, and policy never permits the agent more than the user could do directly. ServiceNow's CTO has described an internal HR agent that, during testing, held such broad HR-data permissions that a persistent employee could talk it into changing their own salary, a failure that attribute-level limits on the agent would have prevented.

### 3. Policy Authoring and Rollout
Attribute Catalog, Combining Algorithm, and Shadow Evaluation:

* **Fix the Combining Algorithm**: Policy sets use deny-overrides, so any matching Deny rule prevails over any Permit, and PEPs treat NotApplicable and Indeterminate results as Deny.
* **Test and Shadow-Evaluate Policies**: Policies are stored in version control with named owners and ship with permit and deny scenarios, including missing attributes and expired device compliance, then run alongside existing access checks while every decision difference is logged and explained before enforcement begins.
* **Roll Out by Resource Class**: Enforcement starts with a single, well-understood resource class such as internal document repositories, then extends to more sensitive systems once decision latency, attribute availability, and help-desk impact are measured.

### 4. Decision Service Oversight
Attribute Freshness, Decision Logging, and Availability:

* **Attribute Catalog and Freshness Monitoring**: Each attribute is documented with its authoritative source, owner, allowed values, and maximum acceptable staleness, and PIP connectors alert when a source stops updating, since a terminated employee whose HR attribute never refreshes will keep satisfying policies written for active staff.
* **Decision Logging and Access Simulation**: Every PDP decision is recorded with the attributes evaluated and the policy version applied, and resource owners can query which populations the current policy set would permit, giving access reviews such as those in CySA Study Notes #075 a concrete picture of who can reach sensitive data.
* **Resilient but Fail-Closed Decision Service**: PDP instances run in multiple zones with local policy caches, a PEP that cannot reach any PDP denies access instead of falling back to a permissive default, and every policy change carries a version identifier so it can be rolled back immediately.

### 5. Conclusion
Attributes let one policy express what hundreds of roles could only approximate, provided those attributes come from authoritative systems rather than the requester and every uncertain result resolves to denial.

A redundant but fail-closed decision service, complete decision logs, and policies tested like code make context-aware authorization governable under Domain 5, including for AI agents whose access must never exceed that of the person they act for.

---
# CySA学習ノート #073

## 属性ベースアクセス制御 — ポリシー決定点の構成、属性の出所管理、および拒否優先によるポリシー結合

### サマリー・ダイジェスト
役割ベースのアクセス制御は権限が職位に従う間は機能しますが、判断がデータの機密度、端末の状態、発信地、時刻、記録された目的に同時に依存するようになると、NIST SP 800-162の属性ベースアクセス制御が、誰も点検できない役割を増やす代わりに、要求のたびにそれらの事実を評価します。

本論文はCISSPドメイン5に基づき、執行、判断、管理、属性供給の各機能をXACMLの参照構成要素へ分離し、競合や属性の欠落を拒否へ帰着させるとともに、同じモデルを利用者の代わりに動作するAIエージェントにも適用します。

---
### 1. 役割モデルの飽和
認可論理が役割の表現力を超えた兆候:

* **役割の爆発的増加**: 部署、資格区分、地域、案件の組み合わせをそれぞれ個別の役割として定義すると、数千の役割が生まれ、点検者が意味のある認定を行えなくなります。利用者が役割を蓄積するにつれて、アクセス権も徐々に拡大します。
* **文脈を考慮しない判断**: 役割は利用者が誰であるかを表すだけで、要求時の状況を表しません。そのため、社内の管理端末からのアクセスにも、海外の不明な端末からの深夜のアクセスにも同じ権限を与えてしまいます。
* **要求者が提示する属性**: 部署や資格区分などの属性を、利用者が操作し得る要求ヘッダやクライアント側のトークンから受け取る設計では、呼出し元はアクセスを得られる属性を自ら申告するだけで済んでしまいます。

### 2. 参照構成要素の分離
PEP・PDP・PAP・PIPの責務:

* **ポリシー執行点と決定点**: 各資源の前段にあるポリシー執行点（PEP）は認可要求を生成し、明示的な許可（Permit）を受け取らない限り要求を遮断します。ポリシー決定点（PDP）はPermit、Deny、NotApplicable、Indeterminateのいずれかを、個人識別番号の欄の伏字化といった義務事項とともに返します。2026年1月に最終仕様として承認されたOpenID AuthZEN Authorization API 1.0は、このPEPとPDPの間のやり取りを標準化し、異なる事業者の執行点と判断基盤が相互に連携できるようにします。
* **管理、情報、および属性の出所**: ポリシー管理点（PAP）はポリシーを作成し版管理する唯一の場所です。ポリシー情報点（PIP）は、人事システム、端末管理基盤、CySA学習ノート #027 で述べたデータ分類台帳などの正規情報源からサーバ側で属性を取得し、要求者が直接設定できる属性は無視します。
* **主体としてのAIエージェント**: AIエージェントが利用者の代わりに動作する場合、要求にはエージェントと委任元の利用者の双方の属性を含め、利用者が直接行える範囲を超える操作をエージェントに許可するポリシーは書きません。ServiceNowのCTOは、試験段階の社内人事エージェントが人事データに対する過大な権限を持っていたため、粘り強く対話した従業員が自分の給与を変更させることができた事例を明かしています。エージェントに属性単位の制限を設けていれば、この失敗は防げたはずです。

### 3. ポリシーの作成と展開
属性台帳、結合方式、および並行評価:

* **結合方式の固定**: ポリシーセットには拒否優先（deny-overrides）方式を用い、該当する拒否規則が一つでもあれば許可規則に優先させます。PEPはNotApplicableおよびIndeterminateの結果を拒否として扱います。
* **ポリシーの試験と並行評価**: ポリシーは責任者を明記して版管理に格納し、属性の欠落や端末の適合状態の期限切れを含む許可・拒否の想定事例を付属させます。そのうえで既存のアクセス確認と並行して稼働させ、判断の差異をすべて記録し説明してから、強制適用を開始します。
* **資源区分ごとの展開**: 強制適用は、社内文書の保管領域など理解の進んだ単一の資源区分から開始し、判断の遅延、属性の可用性、ヘルプデスクへの影響を測定したうえで、より機微なシステムへ拡大します。

### 4. 判断基盤の監督
属性の鮮度、判断の記録、および可用性:

* **属性台帳と鮮度の監視**: 各属性について正規情報源、責任者、許容値、許容される最大の鮮度遅延を文書化し、情報源の更新が停止した場合はPIPの連携機構が警報を発します。人事属性が更新されない退職者は、在籍者向けに作成されたポリシーを満たし続けてしまうためです。
* **判断の記録とアクセス模擬**: PDPのすべての判断を、評価した属性と適用したポリシーの版とともに記録します。資源責任者は現行のポリシーのもとでどの利用者集団が許可されるかを照会でき、CySA学習ノート #075 のようなアクセス点検に、誰が機微データに到達できるかの具体像を提供します。
* **冗長化しつつ閉鎖側で失敗する判断基盤**: PDPは複数の区画にローカルのポリシーを保持させて配置しますが、いずれのPDPにも到達できないPEPは、許可側の既定値に切り替えるのではなくアクセスを拒否します。ポリシーの変更にはすべて版の識別子を付し、直ちに切り戻せるようにします。

### 5. 結論
属性は、数百の役割でも近似しかできなかった条件を一つのポリシーで表現できますが、それは属性が要求者ではなく正規のシステムから供給され、不確実な結果がすべて拒否へ帰着する場合に限られます。

冗長化しつつ閉鎖側で失敗する判断基盤、完全な判断記録、コードと同様に試験されるポリシーが、文脈に応じた認可をドメイン5のもとで統治可能にし、それは委任元の利用者を超える権限を決して持ってはならないAIエージェントにも及びます。
