# CySA Study Notes #076

## Penetration Test Governance — Rules of Engagement Authorization, Scope Boundary Control, and Finding Custody

### Summary Digest
A penetration test uses the same techniques as an intrusion, and what separates the two is documented permission, a verified scope, and controlled handling of everything the test reveals, so this paper treats that governance as a CISSP Domain 6 control in its own right.

Drawing on the phases in NIST SP 800-115, it specifies threat-model-driven scoping, signed rules of engagement, ownership verification, bounded AI-assisted tooling, stop conditions, and remediation through CySA Study Notes #004 that closes only on retest.

---
### 1. Unauthorized or Unbounded Testing
Failure Modes Before and During an Engagement:

* **Missing or Informal Authorization**: Testing begun on a verbal request from someone without authority over the target can expose testers and the organization to liability under unauthorized-access laws, even when intentions are good.
* **Scope Including Third-Party Assets**: Address ranges or domains listed carelessly may belong to a hosting provider, a SaaS vendor, or a former owner, and testing them affects systems the organization has no right to probe.
* **No Agreed Halt Mechanism**: Without named contacts and criteria for pausing, a test that degrades a production service or uncovers evidence of a real intrusion continues while nobody with authority knows about it.

### 2. Authorization Instruments
Rules of Engagement, Ownership Proof, and Tester Vetting:

* **Objective-Driven Scoping and Test Type Selection**: Test objectives are derived from the threat model built with the STRIDE process of CySA Study Notes #055, so each engagement answers a specific question such as whether an external attacker can reach payment data, and the organization chooses deliberately between external and internal perspectives and between black-box, gray-box, and white-box knowledge.
* **Signed Rules of Engagement With Verified Ownership**: A document approved by the system owner and an executive with authority lists in-scope assets, permitted techniques, excluded actions, test windows, and data-handling limits, and every in-scope IP range, hostname, and cloud account is checked against registry records, the CMDB reconciled in CySA Study Notes #058, and each cloud provider's published testing policy.
* **Vetted Testers and Bounded AI-Assisted Tooling**: Testers are background-checked and bound by confidentiality terms, tools run from designated source addresses that security operations can recognize, and AI testing agents are confined by a scope allowlist enforced outside the agent, with every tool call logged and a kill switch held by the engagement lead. This matters because OpenAI's GPT-6 Astra, released in September 2026, was the first model the company rated Critical for cybersecurity capability, able to find and exploit previously unknown flaws without step-by-step human guidance. Governments now run the same model at national scale: Japan's Ministry of Economy, Trade and Industry announced in October 2026 a white-hat team at the Information-technology Promotion Agency built around AI-assisted penetration testing, and on December 22, 2026, the minister reported that the team had launched with about 140 members whose main task is attacking the test environments of critical infrastructure operators such as power and gas companies, a scope limited to test systems by design.

### 3. Engagement Control Sequence
Kickoff, Live Coordination, and Stop Conditions:

* **Kickoff and Live Coordination**: The security operations lead receives the source addresses and schedule, or, in a blind test, a sealed copy is held by a designated authority who can confirm the test if an alert escalates, and an out-of-band channel to named owner contacts stays open throughout the window.
* **Timestamped Logging and Mandatory Stop**: Testers record each significant action with time, source address, and target so defenders can separate test traffic from any genuine attack, and testing halts at once if a critical system degrades, data outside agreed limits is encountered, or artifacts of a prior compromise are found, which then pass to the incident process in CySA Study Notes #033.
* **Immediate Notice of Critical Findings**: Findings that expose the organization to severe, easily exploitable risk are reported to the system owner within an agreed number of hours instead of waiting for the final report.

### 4. Finding Custody and Remediation Tracking
Report Protection, Retest, and Program Metrics:

* **Findings as Sensitive Data and Certified Destruction**: Reports detailing exploitable weaknesses are classified at a high tier, encrypted, and shared on a need-to-know basis, and at close testers confirm in writing that captured credentials, data, and working files have been destroyed, while any credentials exposed during the test are rotated.
* **Remediation With Verified Retest**: Each finding enters the vulnerability management workflow from CySA Study Notes #004 with an owner and due date, and is closed only after a retest confirms the fix.
* **Trend Review and Tester Independence**: Recurring finding categories such as default credentials or missing patches are reported to leadership as process weaknesses, testing providers are rotated periodically, and teams that built or operate a system do not test it themselves.

### 5. Conclusion
The same technique is a defensive assessment or an offense depending on whether written authority and a verified scope stand behind it, and that line matters more now that AI models can find and exploit unknown flaws without step-by-step human direction.

Signed rules of engagement, technically enforced scope, clear stop conditions, protected findings, and retest-verified remediation keep penetration testing a Domain 6 control that measurably reduces exposure instead of creating new risk.

---
# CySA学習ノート #076

## ペネトレーションテストのガバナンス — 実施規定による許可、対象範囲の境界統制、および検出事項の保全管理

### サマリー・ダイジェスト
ペネトレーションテストは侵入と同じ手法を用い、両者を分けるのは文書化された許可、確認済みの対象範囲、そして試験で明らかになったすべての情報の統制された取り扱いであるため、本論文はこの統治そのものをCISSPドメイン6の統制として扱います。

NIST SP 800-115に示される各段階を踏まえ、脅威モデルに基づく範囲設定、署名済みの実施規定、保有の確認、範囲が制限されたAI支援の試験ツール、中止条件、そしてCySA学習ノート #004 を通じて再試験によってのみ完了する是正を規定します。

---
### 1. 無許可または無制限の試験
試験の開始前および実施中に生じる失敗:

* **許可の欠如または非公式な許可**: 対象への権限を持たない者からの口頭の依頼で試験を開始すると、意図が善良であっても、試験者と組織が不正アクセスを禁じる法律に基づく責任を問われるおそれがあります。
* **第三者資産を含む対象範囲**: 不用意に列挙されたアドレス範囲やドメインは、ホスティング事業者、SaaS事業者、あるいは以前の保有者に属している場合があります。それらを試験すれば、組織に調査の権限がないシステムに影響を与えます。
* **合意された中止手段の欠如**: 連絡先と一時停止の基準が定められていなければ、本番サービスを劣化させた試験や、実際の侵入の痕跡を発見した試験が、権限を持つ者の把握しないまま続行されます。

### 2. 許可の文書体系
実施規定、保有の証明、および試験者の審査:

* **目的主導の範囲設定と試験種別の選択**: 試験の目的は、CySA学習ノート #055 のSTRIDEの手順で構築した脅威モデルから導き、各試験が「外部の攻撃者が決済データに到達できるか」といった具体的な問いに答えるようにします。外部・内部の視点、およびブラックボックス、グレーボックス、ホワイトボックスという事前知識の水準も意図的に選択します。
* **保有確認を伴う署名済みの実施規定**: システム責任者と権限を持つ役員が承認する文書に、対象資産、許可する手法、除外行為、試験時間帯、データ取り扱いの上限を明記します。対象とするすべてのIPアドレス範囲、ホスト名、クラウドアカウントは、登録機関の記録、CySA学習ノート #058 で照合したCMDB、各クラウド事業者が公表する試験方針と突き合わせます。
* **審査済みの試験者と範囲が制限されたAI支援ツール**: 試験者は身元審査を受けて守秘条項に拘束され、試験用ツールはセキュリティ運用部門が識別できる指定の送信元アドレスから実行します。AIによる試験エージェントは、エージェントの外側で強制される対象範囲の許可リストに閉じ込め、すべてのツール呼び出しを記録し、試験責任者が停止スイッチを保持します。2026年9月に公開されたOpenAIのGPT-6 Astraは、同社が初めてサイバーセキュリティ能力を「Critical」と判定したモデルであり、未知の欠陥を人間の段階的な指示なしに発見し悪用できるためです。政府も同じ考え方を国の規模で使い始めています。日本の経済産業省は2026年10月、AIを使った侵入試験を柱とするホワイトハッカーのチームを情報処理推進機構（IPA）に置くと発表し、2026年12月22日には、約140人のチームが発足し、電気やガスなどの重要インフラを担う企業の試験環境を実際に攻撃することが主な活動になると大臣が説明しました。対象を試験用のシステムに限ることが、はじめから設計に組みこまれています。

### 3. 実施統制の手順
開始時の共有、実施中の連携、および中止条件:

* **開始時の共有と実施中の連携**: セキュリティ運用の責任者に送信元アドレスと日程を通知します。予告なしの試験の場合は、警報が上位へ報告された際に試験であることを確認できる指定責任者が封緘した写しを保管し、試験時間中は指定された責任者の連絡先と通常業務とは別系統の連絡経路を維持します。
* **時刻付きの操作記録と中止の義務化**: 試験者は主要な操作ごとに時刻、送信元アドレス、対象を記録し、防御側が試験の通信と真の攻撃を区別できるようにします。重要システムが劣化した場合、合意した上限を超えるデータに接した場合、または過去の侵害の痕跡を発見した場合は直ちに試験を中止し、CySA学習ノート #033 のインシデント対応手順へ引き継ぎます。
* **重大な検出事項の即時通知**: 深刻かつ容易に悪用可能なリスクに組織をさらす検出事項は、最終報告書を待たず、合意した時間内にシステム責任者へ報告します。

### 4. 検出事項の保全と是正の追跡
報告書の保護、再試験、および計画全体の指標:

* **機微情報としての検出事項と消去証明**: 悪用可能な弱点を詳述する報告書は上位の分類区分とし、暗号化したうえで知る必要のある者に限り共有します。終了時に、試験者は取得した資格情報、データ、作業ファイルを消去したことを書面で確認し、試験中に露出した資格情報は更新します。
* **再試験を伴う是正**: 各検出事項は、責任者と期限を付してCySA学習ノート #004 の脆弱性管理手順に登録され、再試験で修正が確認された時点で初めて完了とします。
* **傾向分析と試験者の独立性**: 既定の資格情報やパッチ未適用など、繰り返し現れる検出区分は業務手順の弱点として経営層へ報告します。試験事業者は定期的に交代させ、システムを構築または運用するチームが自ら試験することはしません。

### 5. 結論
同じ手法であっても、書面による権限と確認済みの対象範囲の裏付けがあるか否かによって防御的な評価にも攻撃にもなり、AIモデルが人間の段階的な指示なしに未知の欠陥を発見し悪用できるようになった今、その境界はさらに重要になっています。

署名済みの実施規定、技術的に強制される対象範囲、明確な中止条件、保護された検出事項、再試験で確認される是正により、ペネトレーションテストは新たなリスクを生むことなく、リスクを測定可能な形で低減するドメイン6の統制として維持されます。
