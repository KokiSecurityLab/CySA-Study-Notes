# CySA Study Notes #078

## Application Security Testing — SAST, DAST, and IAST Coverage, Pipeline Gate Calibration, and Finding Triage Discipline

### Summary Digest
Static, dynamic, and interactive testing tools each see a different slice of an application, so relying on any one of them leaves predictable blind spots in the secure development lifecycle of CySA Study Notes #039, and AI-generated code now arrives faster than many teams can test it.

Aligned with CISSP Domain 6, this paper assigns each technique to the defects it detects best, adds composition, secret, and infrastructure-as-code scanning, measures coverage per application, and calibrates gates so developers trust the findings enough to fix them.

---
### 1. Single-Technique Blind Spots
What Each Testing Approach Cannot See Alone:

* **Static and Dynamic Blind Spots**: SAST can trace tainted input to a dangerous sink but cannot see server configuration, deployed headers, or authentication behavior that exists only at runtime, while DAST probes a running application from outside but cannot test code paths its crawler never reaches, such as functions behind multi-step workflows.
* **Components, Secrets, and Infrastructure Definitions**: Most application code is open-source dependencies whose known flaws first-party scanners are not designed to find, and credentials committed to repositories or misconfigured infrastructure-as-code templates create exposure before any application code runs.
* **Unmeasured Coverage at AI-Generated Volume**: Teams that report the number of findings but not which applications were actually scanned cannot distinguish a clean result from an untested one, a gap widened by AI-assisted development. Tricentis's 2026 Quality Transformation Report found that 60 percent of organizations deploy untested code to production, with 30 percent citing a volume of AI-generated code too large to test fully.

### 2. Complementary Technique Assignment
Strengths Matched to Defect Classes:

* **SAST in the Developer Loop and DAST Against Staging**: Static analysis runs on every pull request to catch injection flaws, unsafe deserialization, and hard-coded secrets before code merges, and authenticated dynamic scans run against a production-like staging environment after each deployment to validate transport security, session handling, and server configuration.
* **IAST During Functional Testing**: Interactive testing agents instrument the application while existing automated tests execute, observing actual data flow at runtime and confirming exploitability with far fewer false positives, within the languages the agent supports.
* **Composition, Secret, and Infrastructure-as-Code Scanning**: Dependency manifests and lockfiles are checked against vulnerability databases with reachability analysis where available, pre-commit hooks and pipeline checks detect credentials before they are pushed, and infrastructure templates are evaluated against configuration policy before any resource is provisioned.

### 3. Pipeline Integration Procedure
Baseline Scan, Gate Thresholds, and Exception Handling:

* **Triaged Baseline and Calibrated Gates**: An initial scan of each repository is triaged so existing findings enter the backlog and only newly introduced high-severity issues block merges, and rules become blocking only after their precision is measured against the codebase or a reference suite such as the OWASP Benchmark.
* **Correlated Findings Routed to Owning Teams**: Results from all scanners flow into a single findings platform that merges duplicates, each confirmed finding is assigned to the owning team with a severity-based deadline, and pull requests produced by AI coding assistants or agents pass through the same gates and owner review as human-written code.
* **Documented Suppressions Only**: A developer marking a finding as a false positive or accepted risk must record the reason, which a security engineer reviews, preventing silent suppression from erasing genuine defects.

### 4. Testing Program Measurement
Coverage Inventory, Remediation Timeliness, and Tool Validation:

* **Coverage Inventory and Remediation Timeliness**: Each application in the asset inventory is recorded with the techniques applied, the date of the last scan, and gaps such as unsupported languages, and remediation time is tracked per team by severity, feeding the prioritization model in CySA Study Notes #004.
* **Per-Rule Precision and Versioned Configuration**: False-positive rates are recorded per rule from triage decisions so noisy rules are tuned or disabled, and rule sets, exclusions, and scanner credentials are kept under version control so an exclusion that silently removes a directory from scanning is visible in review.
* **Periodic Tool Validation With Seeded Defects**: Known vulnerable code is planted in a test application each quarter to confirm each tool still detects what it claims to, catching silent regressions after tool upgrades or configuration changes.

### 5. Conclusion
SAST, DAST, and IAST fail in different places, which is why combining them with composition, secret, and infrastructure-as-code checks and a per-application coverage inventory prevents an untested application from being reported as clean.

Gates calibrated to confirmed accuracy, correlated findings with owners, documented suppressions, and seeded-defect validation keep developers trusting the results, which matters more as AI-generated code expands what must be tested under Domain 6.

---
# CySA学習ノート #078

## アプリケーションセキュリティテスト — SAST・DAST・IASTの網羅範囲、パイプライン判定基準の調整、および検出事項の選別規律

### サマリー・ダイジェスト
静的・動的・対話型の各試験ツールはそれぞれアプリケーションの異なる側面しか捉えないため、いずれか一つに依存するとCySA学習ノート #039 で示したセキュアSDLCに予測可能な死角が残り、さらに現在はAIが生成するコードが多くのチームの試験能力を上回る速さで届いています。

本論文はCISSPドメイン6に沿って、各手法をそれが最も得意とする欠陥の検出に割り当て、構成分析、秘密情報、Infrastructure as Codeの検査を加え、アプリケーションごとに網羅範囲を測定するとともに、開発者が検出事項を信頼して修正するよう判定基準を調整します。

---
### 1. 単一手法の死角
各試験手法が単独では捉えられない領域:

* **静的解析と動的検査の死角**: SASTは汚染された入力が危険な処理へ到達する経路を追跡できますが、サーバ設定、実際に送出されるヘッダ、実行時にのみ現れる認証動作は確認できません。DASTは稼働中のアプリケーションを外部から検査しますが、複数段階の業務手順の奥にある機能など、巡回機能が到達しないコード経路は試験できません。
* **部品、秘密情報、および基盤定義**: アプリケーションのコードの大半はオープンソースの依存部品であり、その既知の欠陥は自社コード向けの検査ツールが本来検出する対象ではありません。リポジトリにコミットされた資格情報や設定不備のあるInfrastructure as Codeのテンプレートは、アプリケーションのコードが動作する前から露出を生みます。
* **AI生成コードの量のもとで測定されない網羅範囲**: 検出件数は報告しても、実際にどのアプリケーションを検査したかを報告しないチームは、問題のない結果と未試験の結果とを区別できず、AIを活用した開発はこの欠落を広げています。Tricentisの「クオリティー・トランスフォーメーション・レポート2026」によれば、組織の60％が未試験のコードを本番環境へ展開しており、30％がその理由に、すべてを試験しきれないほどのAI生成コードの量を挙げています。

### 2. 相互補完的な手法の割当
欠陥の種類に応じた各手法の強み:

* **開発者の作業過程でのSASTと検証環境に対するDAST**: 静的解析はすべてのプルリクエストで実行し、コードが統合される前に注入の欠陥、安全でない逆シリアル化、埋め込まれた秘密情報を検出します。認証付きの動的検査は、各デプロイ後に本番相当の検証環境に対して実行し、通信の保護、セッション管理、サーバ設定を確認します。
* **機能試験と同時に行うIAST**: 対話型試験のエージェントは、既存の自動試験の実行中にアプリケーションを計装し、実行時の実際のデータの流れを観測します。エージェントが対応する言語の範囲内で、はるかに少ない誤検知で悪用可能性を確認できます。
* **構成分析、秘密情報、およびInfrastructure as Codeの検査**: 依存関係の定義ファイルと固定ファイルを、利用可能な場合は到達可能性分析とともに脆弱性データベースと照合します。コミット前のフックとパイプラインの検査で資格情報をプッシュ前に検出し、基盤のテンプレートは資源が構築される前に構成方針に照らして評価します。

### 3. パイプラインへの組込み手順
基準となる検査、判定閾値、および例外処理:

* **選別済みの基準と調整された判定基準**: 各リポジトリの初回検査結果を選別して既存の検出事項を未処理一覧へ登録し、統合を阻止するのは新たに持ち込まれた高深刻度の問題のみとします。各規則は、対象コードやOWASP Benchmarkなどの参照用試験群に対して適合率を測定した後に初めて阻止規則として有効化します。
* **相関され担当チームへ割り当てられる検出事項**: すべての検査ツールの結果を重複を統合する単一の基盤へ集約し、確認済みの各検出事項を深刻度別の期限とともにコードを所有するチームへ割り当てます。AIのコーディング支援やエージェントが作成したプルリクエストも、人が書いたコードと同じ判定基準と責任者のレビューを通過させます。
* **文書化された抑止のみを許可**: 開発者が検出事項を誤検知またはリスク受容として扱う場合は理由の記録を必須とし、セキュリティ担当者が点検します。黙った抑止によって真の欠陥が消されることを防ぎます。

### 4. 試験計画の測定
アプリケーション別の網羅台帳、是正の迅速性、およびツールの妥当性確認:

* **網羅台帳と是正の迅速性**: 資産台帳の各アプリケーションについて、適用した手法、最終検査日、非対応言語などの欠落を記録します。是正に要した時間は深刻度別にチームごとに追跡し、CySA学習ノート #004 の優先順位付けモデルに反映します。
* **規則ごとの適合率と版管理される設定**: 選別の判断から規則ごとの誤検知率を記録し、誤検知の多い規則は調整または無効化します。規則群、除外設定、検査用の資格情報は版管理し、あるディレクトリを黙って検査対象から外す除外が点検の場で見えるようにします。
* **既知欠陥の埋込みによる定期的なツール検証**: 四半期ごとに既知の脆弱なコードを試験用アプリケーションに埋め込み、各ツールが主張どおりに検出できることを確認します。ツールの更新や設定変更後の検出能力の低下を捉えるためです。

### 5. 結論
SAST、DAST、IASTはそれぞれ異なる箇所で見落としを生じるからこそ、構成分析、秘密情報、Infrastructure as Codeの検査とアプリケーション別の網羅台帳を組み合わせることで、未試験のアプリケーションが問題なしと報告される事態を防げます。

確認済みの精度に基づく判定基準、責任者の付いた相関済みの検出事項、文書化された抑止、既知欠陥による検証が開発者の信頼を保ち、その信頼は、AI生成コードによってドメイン6で試験すべき対象が広がるほど重要になります。
