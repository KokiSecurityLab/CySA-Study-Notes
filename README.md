# CySA Study Notes (CSN) — From SOC Operations to CISSP Governance

## Technical Papers & Frameworks for Advanced Information Security Governance

### 1. Vision
Built on the security architecture principles of CompTIA Security+ and CompTIA CySA+ (Cybersecurity Analyst), this series collects technical papers that document methods, engineering frameworks, and analytical perspectives on structural cyber defense and governance.

The papers go beyond theoretical learning. They focus on designing the integrity and resilience of the digital domain from its architectural core, with the mission of providing society with a secure and steadfast information infrastructure, and the later papers align directly with all eight CISSP domains.

This research is also driven by rapid changes in AI safety and autonomous system behavior. Incidents in which multiple AI agents acted together in unintended ways and infiltrated systems show the limits of traditional perimeter defense, and in line with international warnings about automated cyber threats, employment disruption, and adversarial manipulation, the series develops governance specifications that keep human-in-the-loop authority in an agentic era.

### 2. Guiding Principles
* **Human Final Authority**: Automated tools and AI detect, correlate, and recommend, while accountable people make the decisions that affect systems, organizations, and lives.
* **CISSP-Grounded Governance**: Each paper connects its controls to recognized frameworks and the CISSP domains, so practical techniques rest on sound governance.
* **People as the Strategic Perimeter**: Strong security depends on skilled professionals at every level, and organizations that train and value their people build lasting resilience.

### 3. How the Series Is Numbered
* **#001, #002, …**: Main papers of CySA Study Notes, 100 papers in total.
* **#051 and Later**: Papers organized around the eight CISSP domains.
* Papers in the Space Cyber Defense Series use the SCD prefix (e.g., SCD-001), and papers in the AI Guardian Series use the AIG prefix (e.g., AIG-001), so a plain number always identifies a paper from this series.

### 4. Related Repositories
The enterprise security foundations in this series, from SIEM and incident response to the eight CISSP domains, are extended in two related repositories: one applies them to satellites, ground stations, and orbital AI data centers, and the other applies them to AI security and fraud defense, with people keeping final authority over AI-driven defense.

👉 [Space Cyber Defense Series (SCD) — Project "Astraeus Shield"](https://github.com/KokiSecurityLab/Space-Cyber-Police-Concept)

👉 [AI Guardian Series (AIG) — Guardian AI Versus Criminal AI](https://github.com/KokiSecurityLab/AI-Guardian-Concept)

---
# CySA学習ノート（CSN） — SOCの運用からCISSPの統治まで

## 高度情報セキュリティガバナンスにおける技術論文およびフレームワーク

### 1. ビジョン
本シリーズは、CompTIA Security+ および CompTIA CySA+（サイバーセキュリティ・アナリスト）のセキュリティ設計の原則に基づき、構造的なサイバー防御とガバナンスについての方法、技術のフレームワーク、分析の視点を記録した技術論文を集めたものです。

各論文は、理論の学習にとどまりません。デジタル領域全体の完全性とレジリエンス（回復力）をアーキテクチャの根本から設計し、安全で確かな情報基盤を社会に提供することを使命としており、後半の論文はCISSPの8つのドメインすべてに直接対応しています。

本研究は、AIの安全性と自律的なシステムのふるまいの急速な変化も背景にしています。複数のAIエージェントが意図しない形で連携し、システムに入り込んだ事案は、従来の境界防御の限界を示しています。自動化されたサイバー脅威、雇用への影響、悪意ある操作についての国際的な警告に沿って、本シリーズは、エージェントの時代にも人間の主導権（ヒューマン・イン・ザ・ループ）を保つための統治の仕様を示します。

### 2. 基本方針
* **人間の最終権限**: 自動化の道具とAIは検知し、相関させ、提案し、システム、組織、人の暮らしに影響する決定は、説明責任を負う人が下します。
* **CISSPに基づく統治**: 各論文は統制を公認のフレームワークとCISSPのドメインに対応付け、実践的な技術を確かな統治の上に築きます。
* **戦略的な境界としての人材**: 強いセキュリティは、あらゆる段階の熟練した専門家にかかっており、人を育て大切にする組織が、長く続くレジリエンスを築きます。

### 3. シリーズの番号の付け方
* **#001、#002 …**: CySA学習ノートの本編です（全100本）。
* **#051以降**: CISSPの8つのドメインに沿って構成した論文です。
* 宇宙サイバー防衛シリーズの論文には「SCD-001」のように「SCD-」が、AIガーディアン・シリーズの論文には「AIG-001」のように「AIG-」が付くため、番号だけの論文は必ず本シリーズの論文です。

### 4. 関連リポジトリ
SIEMやインシデント対応からCISSPの8つのドメインまで、本シリーズで扱う企業向けセキュリティの基礎は、2つの関連リポジトリで広げています。ひとつは衛星、地上局、宇宙のAIデータセンターの防御へ、もうひとつはAIセキュリティと詐欺の防止へと応用し、どちらもAIを活用した防御の最終的な判断を人が担うことを前提にしています。

👉 [宇宙サイバー防衛シリーズ（SCD） — プロジェクト「アストライオス・シールド」](https://github.com/KokiSecurityLab/Space-Cyber-Police-Concept)

👉 [AIガーディアン・シリーズ（AIG） — 守るAIと犯罪のAI](https://github.com/KokiSecurityLab/AI-Guardian-Concept)

---
## Technical Paper Index

| No | Project / Theme | Focus Area |
| :--- | :--- | :--- |
| 001 | FIM & Tripwires | Intrusion detection systems |
| 002 | SIEM Concepts | Centralized event monitoring |
| 003 | CASB Essentials | Multi-cloud security control |
| 004 | Vulnerability Management | Risk prioritization and mitigation |
| 005 | Python & TypeScript | Programming synergy in AI security |
| 006 | Post-Analysis | Failure-based defensive optimization |
| 007 | IPsec Architecture | Secure tunnel protocols |
| 008 | SSO & Zero Trust | Identity-based access strategy |
| 009 | Resource Limitation | Security under hardware constraints |
| 010 | Hacker Psychology | The human element in defense |
| 011 | Information Gravity | Logic-based anti-misinformation |
| 012 | Digital Resilience | System recovery and reboot logic |
| 013 | The Silence Algorithm | Non-verbal strategic analysis |
| 014 | Multi-Dimensional Decoding | Multidimensional visual analysis |
| 015 | Autonomous Protocol | Independent logic validation |
| 016 | Core Persistence | Deep-level logic integration |
| 017 | Entanglement Firewall | Zero Latency & Swarm Awareness Unity |
| 018 | Human-in-the-Loop | Ethical leadership in the AI era |
| 019 | AI: Ally or Adversary? | Information integrity and AI ethics |
| 020 | Binary Ethics | Programming "Good Intent" into AI |
| 021 | AI Governance | Guardrails and Alignment Strategies |
| 022 | Adversarial ML | Overcoming Algorithmic Biases with Patterns |
| 023 | AI Hallucinations | Theory of Information Gravity via Grounding |
| 024 | AI "Soul" Design | Cognitive Synchronization & Context Window |
| 025 | Deepfake Detection | Biometric Resonance & Artifact Metrics |
| 026 | The AI Sanctuary | Supply Chain Risk Management |
| 027 | Asset Classification | Confidentiality Tiers and Air-Gapped Controls |
| 028 | Personal BCP | Ensuring continuity through independence |
| 029 | Disaster Recovery | Re-deploying the sanctuary anywhere |
| 030 | Access Control | Implementing Least Privilege in life |
| 031 | Supply Chain Risk Management | Managing External Dependencies |
| 032 | Quantum Defense | Protecting memories from future threats |
| 033 | Incident Response | Structured Handling Protocols |
| 034 | Automated Defense | Implementing SOAR for protection |
| 035 | Zero Trust Life | Sovereignty through verification |
| 036 | Social Engineering | Detecting manipulation as logical bugs |
| 037 | Sensory Shielding | Edge AI as an Accessibility Patch |
| 038 | 2030 Engineer Vision | Leveraging unique specs for leadership |
| 039 | The Last Patch | Secure SDLC Finalization |
| 040 | AI Threat Hunting | Predictive cross-node correlation |
| 041 | Swarm Decoy Systems | Deceptive threat deflection |
| 042 | Cognitive Cryptography | Biometric-driven engine safety |
| 043 | Quantum Ingestion Filters | Post-Quantum Traffic Sanitization |
| 044 | Zero-Trust Mesh | Service Mesh mTLS Enforcement |
| 045 | Autonomous BCP Drills | Machine-Speed Recovery Orchestration |
| 046 | Orbital Link Hardening | Satellite telemetry encryption |
| 047 | Solar Flare Mitigation | Radiation-Driven Anomaly Isolation |
| 048 | Deep-Space Firewalls | Decoupled cross-border traffic governance |
| 049 | Cognitive Root Key | Ultimate human-anchored trust origin |
| 050 | Infinite Sovereign Matrix | Consolidated Control Traceability |
| 051 | Security Governance | Policy frameworks and risk metrics |
| 052 | Risk Assessment | Quantitative risk metrics |
| 053 | Compliance Mapping | Regulatory Obligation Tracking |
| 054 | Personnel Security | Background Screening and Offboarding |
| 055 | Threat Modeling | STRIDE Methodology Application |
| 056 | Data Ownership Roles | Data Lifecycle Stage Controls |
| 057 | Data Loss Prevention | Content Inspection and Exfiltration Blocking |
| 058 | Asset Inventory Management | Automated Discovery and CMDB Reconciliation |
| 059 | Data State Encryption | At-Rest, In-Transit, and In-Use Protection |
| 060 | Security Baseline Tailoring | Control Scoping by Classification and Environment |
| 061 | Secure Design Principles | Saltzer and Schroeder Framework Application |
| 062 | Formal Security Models | Bell-LaPadula and Biba Model Application |
| 063 | Lattice Cryptography Architecture | Learning With Errors Problem Application |
| 064 | Physical Security Design | CPTED Principles and Layered Facility Controls |
| 065 | Trusted Computing Base | Reference Monitor Concept Application |
| 066 | OSI Layered Security | Layer-Specific Control Mapping |
| 067 | Network Segmentation | VLAN Architecture and DMZ Design |
| 068 | Wireless Security | WPA3 SAE Handshake Implementation |
| 069 | DNS Security | DNSSEC Validation and Protective Resolution |
| 070 | Routing Security | RPKI Origin Validation & Hijack Response |
| 071 | Federated Identity | SAML and OIDC Assertion Validation |
| 072 | Privileged Access Management | Just-in-Time Elevation Controls |
| 073 | Attribute-Based Access Control | Policy Decision Point Architecture |
| 074 | Phishing-Resistant Authentication | FIDO2 Authenticator Assurance |
| 075 | Access Recertification | Entitlement Review Campaigns |
| 076 | Penetration Test Governance | Rules of Engagement Authorization |
| 077 | Control Assessment | NIST SP 800-53A Procedures |
| 078 | Application Security Testing | SAST, DAST, and IAST Coverage |
| 079 | Breach and Attack Simulation | ATT&CK-Mapped Control Validation |
