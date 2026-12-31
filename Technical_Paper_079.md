# CySA Study Notes #079

## Breach and Attack Simulation — ATT&CK-Mapped Control Validation, Benign Technique Emulation, and Detection Gap Measurement

### Summary Digest
Security tools are purchased for what they are expected to detect, yet exclusions, agents that stop reporting, or a parser changed in the SIEM of CySA Study Notes #002 can remove protection silently, and annual red team exercises leave long intervals in which such regressions go unnoticed.

Aligned with CISSP Domain 6, this paper uses breach and attack simulation to run benign, pre-approved emulations of MITRE ATT&CK techniques frequently in production, scores each on a four-level scale, and feeds every gap into owned remediation and a coverage heatmap.

---
### 1. Assumed Detection Coverage
Gaps Between Purchased Capability and Actual Visibility:

* **Vendor Claims and Silent Telemetry Loss**: A datasheet listing supported ATT&CK techniques describes capability under ideal conditions, not whether the organization's own exclusions and log pipeline let it fire, and an endpoint agent that stops forwarding events or a parsing change in the SIEM from CySA Study Notes #002 can remove detection for whole technique families without any visible error.
* **Prevention-Only Tests and Unactioned Alerts**: Tests that check only whether an action was blocked miss techniques that must be detected and investigated instead, and an alert that fires into an unmonitored queue provides no protection even though tool-centric testing counts it as a success.
* **Annual Intervals Against Machine-Speed Intrusions**: A yearly red team exercise leaves eleven months in which regressions go unnoticed, while the 2026 intrusion investigated by Palo Alto Networks Unit 42 chained more than 50 already-documented ATT&CK techniques through AI agents in under 10 hours, so each of those known techniques needs detection that is verified continuously.

### 2. Simulation Design Principles
Benign Emulation, Technique Mapping, and Outcome Scale:

* **Harmless Artifacts With Built-In Safety Controls**: Simulations reproduce only the observable behavior of a technique, such as a process pattern or a beacon to an organization-controlled endpoint, using inert payloads that cannot encrypt, delete, or exfiltrate real data, and the platform restricts runs to registered agents and allowlisted targets, provides an immediate stop control, and records every action.
* **ATT&CK, ATLAS, and D3FEND Mapping**: Every simulation is tagged with its ATT&CK tactic and technique identifiers so results line up with threat intelligence and the detection rule inventory, AI-enabled applications are also tested against MITRE ATLAS techniques such as prompt injection, and each gap is mapped to MITRE D3FEND countermeasures that indicate which type of control would close it.
* **Four-Level Outcome Scale**: Each run is scored as prevented, detected and alerted, logged but not alerted, or not observed, distinguishing a missing rule from missing telemetry.

### 3. Validation Campaign Workflow
Selection, Authorized Execution, and Result Correlation:

* **Threat-Profile Selection Under Standing Authorization**: Techniques are chosen from those attributed to threat groups known to target the organization's sector, weighted toward initial access, credential access, and lateral movement, and run from registered agents under a standing approval that follows the governance model in CySA Study Notes #076.
* **Automatic Correlation and Analyst Response Measurement**: The platform queries the SIEM and EDR consoles for each simulation's unique marker and records the outcome without relying on self-reporting, and for selected runs the time from alert to triage and the analyst's conclusion are recorded to test whether the process in CySA Study Notes #033 actually engages.
* **Verify Cleanup**: After each campaign, the platform confirms that files, scheduled tasks, and accounts created by the simulation have been removed, leaving no artifacts that could later be mistaken for, or abused as, a real foothold.

### 4. Coverage Improvement Loop
Gap Ownership, Regression Testing, and Leadership Reporting:

* **Owned Remediation and Weekly Regression**: Every technique scored as not observed or logged-only receives a ticket assigned to detection engineering or platform owners and is closed only when the same simulation passes, and a core library of validated techniques re-runs weekly so a detection that silently stops alerting is caught within days.
* **Periodic Purple Team Sessions**: Offensive and defensive staff periodically review simulation results together, tuning detections on the spot and designing new scenarios for techniques the automated library does not yet cover.
* **Risk Register and Coverage Heatmap**: Persistent gaps are recorded in the risk register with their potential impact, and results are summarized as an ATT&CK heatmap trended over time, showing leaders where investment improved detection and where exposure remains.

### 5. Conclusion
Detection that was never tested remains a hope, and detection tested once a year becomes a stale snapshot, especially when an AI-assisted intruder can chain dozens of known techniques in a single working day.

Benign emulations mapped to ATT&CK, correlated automatically with SOC telemetry, and followed by owned fixes and weekly regression runs give Domain 6 a continuously refreshed measure of whether defensive controls still see what they should.

---
# CySA学習ノート #079

## 侵害・攻撃シミュレーション — ATT&CKに対応づけた統制の妥当性確認、無害化された手法の再現、および検知欠落の測定

### サマリー・ダイジェスト
セキュリティ製品は検知が期待される内容に基づいて導入されますが、除外設定、報告を停止したエージェント、CySA学習ノート #002 のSIEMにおける解析処理の変更は気づかれないまま保護を失わせ、年1回のレッドチーム演習ではそうした劣化が見過ごされる長い期間が残ります。

本論文はCISSPドメイン6に沿い、侵害・攻撃シミュレーションによって事前承認済みの無害なMITRE ATT&CK手法の再現を本番環境で高頻度に実行し、各実行を4段階で評価して、すべての欠落を責任者付きの是正と対応状況図へつなげます。

---
### 1. 前提とされた検知範囲
導入した能力と実際の可視性との隔たり:

* **ベンダーの主張とテレメトリの無警告な欠落**: 対応するATT&CK手法を列挙した製品資料は理想的な条件下での能力を示すにすぎず、組織固有の除外設定やログ経路のもとで実際に作動するかは示しません。端末エージェントがイベント送信を停止した場合や、CySA学習ノート #002 のSIEMで解析処理が変更された場合、目に見えるエラーを一切生じないまま、手法群全体の検知が失われることがあります。
* **防止のみの試験と対応されない警報**: 操作が遮断されたかどうかだけを確認する試験は、検知と調査によって対処すべき手法を見落とします。監視されていない待機列に出力される警報は何の保護も提供しませんが、ツール中心の試験ではそれが成功として数えられてしまいます。
* **機械の速度の侵入に対する年1回の試験間隔**: 年1回のレッドチーム演習は、劣化が気づかれない期間を11か月残します。一方で、Palo Alto NetworksのUnit 42が2026年に調査した侵入事案では、AIエージェントが既に文書化された50種以上のATT&CK手法を10時間未満で連鎖させており、既知の手法の一つひとつについて、継続的に検証された検知が必要です。

### 2. シミュレーションの設計原則
無害な再現、手法への対応づけ、および結果の段階評価:

* **組込みの安全統制を伴う無害な痕跡**: シミュレーションは、特定のプロセス挙動や組織が管理する宛先への通信など、手法の観測可能な振る舞いのみを、実データを暗号化、削除、持ち出すことのできない不活性なペイロードで再現します。基盤は実行を登録済みのエージェントと許可リストに載った対象に限定し、即時停止の操作手段を備え、すべての操作を記録します。
* **ATT&CK、ATLAS、およびD3FENDへの対応づけ**: すべてのシミュレーションにATT&CKの戦術と手法の識別子を付与し、結果を脅威情報や検知規則の台帳と対応づけます。AIを組み込んだアプリケーションは、プロンプトインジェクションなどMITRE ATLASの手法でも試験し、各欠落はMITRE D3FENDの対抗策に対応づけて、どの種類の統制がそれを塞ぐかを示します。
* **4段階の結果評価**: 各実行を、防止、検知して警報、記録のみで警報なし、観測なしのいずれかで評価し、規則の欠落とテレメトリの欠落を区別します。

### 3. 妥当性確認キャンペーンの流れ
選定、許可に基づく実行、および結果の相関:

* **常設許可のもとでの脅威プロファイルに基づく選定**: 組織の業種を標的とする既知の脅威グループに帰属する手法から、初期侵入、資格情報の取得、横方向移動に重点を置いて選定し、CySA学習ノート #076 の統治モデルに従った常設の承認のもと、登録済みのエージェントから実行します。
* **自動相関と分析担当者の対応の測定**: 基盤が各シミュレーション固有の識別子をSIEMおよびEDRの管理画面に照会し、自己申告に頼らずに結果を記録します。選定した実行については、警報から選別までの時間と分析担当者の結論を記録し、CySA学習ノート #033 の手順が実際に発動するかを試験します。
* **痕跡除去の確認**: 各キャンペーンの後、シミュレーションが作成したファイル、定期実行タスク、アカウントが削除されたことを基盤で確認し、後に本物の足場と誤認され、あるいは悪用され得る痕跡を残さないようにします。

### 4. 検知範囲の改善循環
欠落の責任割当、回帰試験、および経営層への報告:

* **責任者付きの是正と毎週の回帰実行**: 「観測なし」または「記録のみ」と評価された手法には検知エンジニアリングまたは基盤責任者を担当とするチケットを発行し、同じシミュレーションが合格した時点で完了とします。検証済みの中核手法群は毎週再実行し、警報を発しなくなった検知を数日以内に把握します。
* **定期的なパープルチームの検討会**: 攻撃側と防御側の担当者が定期的にシミュレーション結果を共同で点検し、その場で検知を調整するとともに、自動化された手法群がまだ網羅していない手法の新たな想定を設計します。
* **リスク登録簿と対応状況図**: 解消されない欠落は想定される影響とともにリスク登録簿に記録し、結果をATT&CKの対応状況図として時系列で要約して、投資によって検知が向上した領域と露出が残る領域を経営層に示します。

### 5. 結論
一度も試験されていない検知は期待にすぎず、年1回しか試験されない検知は古い時点情報となり、AIの支援を受けた侵入者が数十の既知の手法を1日の業務時間内に連鎖させ得る今、その差はさらに大きくなります。

ATT&CKに対応づけた無害な再現をSOCのテレメトリと自動的に相関させ、責任者付きの修正と毎週の回帰実行につなげることで、防御統制が本来捉えるべきものを今も捉えているかを、ドメイン6において継続的に更新される指標として測定できます。
