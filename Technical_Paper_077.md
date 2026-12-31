# CySA Study Notes #077

## Control Assessment — NIST SP 800-53A Procedures, Examine-Interview-Test Evidence Methods, and Plan of Action Tracking

### Summary Digest
Selecting and tailoring controls, as CySA Study Notes #060 described, establishes what a system is supposed to do, but policies, diagrams, and questionnaire answers are only claims, and testing those claims is the job of assessment under CISSP Domain 6.

Applying NIST SP 800-53A, this paper decomposes each control into determination statements judged by examining, interviewing, and testing, then carries every weakness into a plan of action and milestones and automatable controls into continuous monitoring.

---
### 1. Unverified Control Claims
Why Documented Controls Often Diverge From Reality:

* **Policy Presence Mistaken for Operation**: An approved access control policy proves only that someone wrote it; without examining system settings and testing behavior, nobody knows whether accounts are actually provisioned the way the policy says.
* **Self-Assessment and Unverified Inheritance**: Teams grading their own controls tend to confirm intended design, and systems relying on a cloud provider or shared platform often mark inherited controls such as physical security or logging as satisfied without confirming what the provider covers and what remains the customer's responsibility.
* **Boundary Drift and Ownerless Findings**: Assessments limited to a system boundary documented years earlier miss components added since, and reports that list weaknesses without an owner, deadline, or resource leave the same findings to reappear in the next cycle.

### 2. SP 800-53A Assessment Structure
Determination Statements, Methods, and Rigor Attributes:

* **Determination Statements and Three Methods**: Each control is decomposed into specific statements, such as whether the organization defines the frequency of account review and whether reviews actually occur at that frequency, and each is judged satisfied or other than satisfied by examining documents and logs, interviewing the people who operate the control, and testing the mechanism itself.
* **Assessment Objects, Depth, and Coverage**: Evidence is gathered from specifications, mechanisms, activities, and individuals, with depth set as basic, focused, or comprehensive and coverage scaled to the system's impact level. NIST's SP 800-53 control overlays for AI systems, still in development, extend the same control framework to AI components such as training data and model weights.
* **Inherited Control Responsibility Assignments**: For controls inherited from a provider, the assessment uses the provider's own authorization or attestation evidence together with a documented split of customer responsibilities, and assesses only the portion the system owner actually operates.

### 3. Assessment Execution Path
Planning, Evidence Collection, and Reporting:

* **Assessment Plan With Boundary Confirmation**: The security assessment plan lists controls in scope, methods, sample sizes, assessors, and rules for production access, and before fieldwork the documented boundary is compared with the CMDB records reconciled under CySA Study Notes #058 so components found outside it are either brought into scope or excluded with a written justification.
* **Direct Sampling and Finding Validation**: Assessors pull samples themselves, for example selecting twenty-five terminated users from HR records and checking each account's disable date, and draft findings are reviewed with the system owner to correct factual errors while the assessor keeps final judgment.
* **Security Assessment Report**: Each determination statement is recorded with its result, the evidence reviewed, and, for anything other than satisfied, a description of the weakness and its potential impact.

### 4. Remediation Accountability
Plan of Action and Milestones, Assessor Independence, and Monitoring Transition:

* **Machine-Readable Plan of Action and Milestones**: Every weakness becomes a POA&M entry with an owner, resources, milestone dates, and a scheduled completion, reviewed monthly by the authorizing official's delegate, and FedRAMP now expects assessment results and POA&Ms in machine-readable form, with NIST's OSCAL as the primary format, so findings can move between tools without being retyped.
* **Independent and Consistent Assessors**: Consistent with control CA-2(1), assessors for high-impact systems are organizationally separate from the teams that design and run the controls, and a second reviewer samples completed determinations to keep judgments consistent across assessors and systems.
* **Evidence Repository and Continuous Monitoring Handoff**: Evidence for each determination is stored with its date and source in a controlled repository, and controls that lend themselves to automation, such as configuration baselines and account status, move into ongoing monitoring under CA-7 once the initial assessment establishes a trustworthy baseline.

### 5. Conclusion
A control counts as implemented only after someone independent has examined, questioned, and tested it against specific statements of what it must achieve, using samples drawn directly from records rather than screenshots prepared by the team being assessed.

Tracking every weakness in a POA&M that is increasingly kept as machine-readable OSCAL data, and moving automatable controls into continuous monitoring, turns control assessment into repeatable Domain 6 evidence on which authorization decisions can safely rest.

---
# CySA学習ノート #077

## 統制評価 — NIST SP 800-53Aの評価手順、文書確認・聴取・試験による証拠収集、および是正行動計画の追跡

### サマリー・ダイジェスト
CySA学習ノート #060 で述べた統制の選定と調整はシステムが何をすべきかを定めるものですが、方針、構成図、質問票への回答はいずれも主張にすぎず、その主張を検証することがCISSPドメイン6における評価の役割です。

本論文はNIST SP 800-53Aを適用し、各統制を文書確認・聴取・試験によって判断される判定文に分解したうえで、すべての弱点を是正行動計画へ、自動化可能な統制を継続的監視へとつなげます。

---
### 1. 未検証の統制主張
文書上の統制が実態から乖離しやすい理由:

* **方針の存在と運用の混同**: 承認済みのアクセス制御方針が証明するのは、誰かがそれを作成したという事実のみです。システム設定の確認と動作の試験を行わない限り、アカウントが方針どおりに付与されているかは誰にも分かりません。
* **自己評価と未検証の継承**: 自らの統制を自ら評価するチームは意図した設計を追認する傾向があります。また、クラウド事業者や共有基盤に依存するシステムは、事業者の対象範囲と利用者側に残る責任を確認しないまま、物理的セキュリティやログ記録などの継承統制を充足済みとすることが少なくありません。
* **評価境界の逸脱と責任者不在の指摘事項**: 数年前に文書化されたシステム境界に限定した評価は、その後に追加された構成要素を見落とします。弱点を列挙するだけで責任者、期限、資源を割り当てない報告書は、同じ指摘事項を次の周期に再出現させます。

### 2. SP 800-53Aの評価構造
判定文、評価方法、および厳格度の属性:

* **判定文と三つの評価方法**: 各統制は、アカウント点検の頻度を組織が定めているか、その頻度で点検が実際に行われているか、といった具体的な文に分解されます。各判定文は、文書や記録の確認、統制を運用する担当者への聴取、機構そのものの試験によって、「充足」または「充足以外」として判定されます。
* **評価対象、深度、および網羅度**: 証拠は仕様、機構、活動、個人から収集し、深度は基本、重点、包括のいずれかとし、網羅度はシステムの影響度に応じて調整します。開発中のNISTのAIシステム向けSP 800-53統制オーバーレイは、同じ統制の枠組みを学習データやモデルの重みといったAIの構成要素へと広げるものです。
* **継承統制の責任分担表**: 事業者から継承する統制については、事業者自身の認可または保証の証拠と利用者側の責任分担表を用い、システム責任者が実際に運用する部分のみを評価します。

### 3. 評価の実施経路
計画、証拠収集、および報告:

* **境界の確認を伴う評価計画**: セキュリティ評価計画書には対象統制、評価方法、抽出件数、評価者、本番環境へのアクセス規則を記載します。実地作業の前に、文書化された境界をCySA学習ノート #058 で照合した資産台帳と比較し、境界の外で見つかった構成要素は評価範囲に追加するか、理由を付して除外します。
* **直接の抽出と検出事項の確認**: 評価者は自ら標本を抽出します。例えば人事記録から退職者25名を選び、各アカウントの無効化日を確認します。検出事項の草案はシステム責任者と確認して事実の誤りを訂正しますが、最終判断は評価者が保持します。
* **セキュリティ評価報告書**: 各判定文について結果と確認した証拠を記録し、「充足以外」の判定については、弱点の内容と想定される影響を記述します。

### 4. 是正の説明責任
是正行動計画、評価者の独立性、および継続的監視への移行:

* **機械可読の是正行動計画**: すべての弱点は、責任者、資源、中間目標日、完了予定日を付してPOA&Mに登録され、承認権者の代理人が毎月点検します。FedRAMPは現在、評価結果とPOA&MをNISTのOSCALを主な形式とする機械可読の形で求めており、検出事項を書き写すことなくツール間で受け渡せるようになっています。
* **独立し一貫した評価者**: 統制CA-2(1)に沿い、高影響度システムの評価者は、評価対象の統制を設計・運用するチームから組織上独立させます。第二の点検者が完了した判定を抽出確認し、評価者間およびシステム間で判断の一貫性を保ちます。
* **証拠の保管庫と継続的監視への引き継ぎ**: 各判定の証拠を日付と出所とともに統制された保管庫に格納します。構成基準やアカウント状態など自動化に適した統制は、初回評価で信頼できる基準が確立された後、CA-7に基づく継続的監視へ移行します。

### 5. 結論
統制が実装済みとみなされるのは、評価対象チームが用意した画面の写しではなく記録から直接抽出した標本を用いて、達成すべき内容を示す具体的な判定文に照らし、独立した者が文書を確認し、聴取し、試験した後に限られます。

すべての弱点を、機械可読のOSCALデータとして管理されつつあるPOA&Mで追跡し、自動化可能な統制を継続的監視へ移すことで、統制評価は、認可の判断を安心して委ねられるドメイン6の再現可能な証拠となります。
