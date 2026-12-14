# CySA Study Notes #072

## Privileged Access Management — Just-in-Time Elevation Controls, Credential Vaulting, and Recorded Administrative Sessions

### Summary Digest
Standing administrator rights are available to an intruder at any hour, so this paper replaces them with approved, time-bound elevation under CISSP Domain 5 and NIST SP 800-53 control AC-6, extending the least-privilege model of CySA Study Notes #030 to the accounts attackers value most.

Privileged accounts are discovered and vaulted, administrators and AI agents hold eligibility rather than active rights, shared credentials are injected into recorded sessions and rotated after use, and the vault itself is governed with separated administration and tested recovery.

---
### 1. Standing Administrator Exposure
Why Permanent Privilege Magnifies Every Compromise:

* **Always-On Group Membership**: An account that permanently belongs to a domain or cloud administrator group gives any attacker who steals its session token full control immediately, with no approval step to slow them down. In the 2026 intrusion investigated by Palo Alto Networks Unit 42, AI agents directed by the attacker reached root credentials and cloud keys within the same window of under 10 hours, leaving no time for a human to notice standing privilege being used.
* **Shared and Unmanaged Service Credentials**: Administrator passwords known to several people, or embedded unchanged in scripts for years, make it impossible to attribute an action to one person, and service accounts with interactive logon rights and non-expiring passwords are rarely reviewed even though weak static passwords on them can be recovered offline once an attacker holds any domain foothold.
* **Cloud Control-Plane Permission Sprawl**: Cloud roles granted wildcard actions for convenience during a project frequently remain after it ends, giving any workload, user, or automation that assumes the role far more authority than its function requires.

### 2. Zero Standing Privilege Model
Eligibility, Activation, and Session Isolation:

* **Eligible, Time-Boxed Roles**: Administrators hold eligibility for a role but no active rights, and activation requires a stated reason, fresh multi-factor authentication, and a second approver for the highest tiers, then expires automatically after a fixed window of one to eight hours. AI agents and automation pipelines receive the same treatment through task-scoped, short-lived credentials instead of permanent administrator roles.
* **Privileged Access Workstations and Tiering**: Elevated sessions originate only from hardened devices with no email or browsing, and administrative tiers are separated so credentials used on domain controllers never touch ordinary servers or workstations where a phishing payload could capture them.
* **Managed Service Identities and Usage-Based Right-Sizing**: Services run under managed identities or group managed service accounts whose credentials are generated and rotated automatically, and cloud roles are compared with the permissions actually exercised over a review window so unused actions can be removed.

### 3. Elevation Request Workflow
Discovery, Checkout, and Post-Use Rotation:

* **Discover and Onboard Privileged Accounts**: Directory, cloud, database, and network device accounts with administrative rights are discovered automatically and onboarded to the vault, and any privileged account found outside the vault is treated as a finding.
* **Ticketed Request, Brokered Checkout, and Rotation**: The administrator requests a specific role for a specific duration linked to a change or incident ticket, the PAM broker injects shared credentials into a proxied, recorded session so the person never sees the password, and the vault rotates the credential once the session ends.
* **Live Session Controls**: The broker alerts on or blocks predefined high-risk commands, such as disabling logging or creating new administrator accounts, and security operations can terminate a session in progress if its activity departs from the approved ticket.

### 4. Privileged Activity Accountability
Recording Review, Break-Glass Custody, and Eligibility Pruning:

* **Session Review and Eligibility Pruning**: Recordings from sessions touching production data or security controls are sampled by reviewers outside the administrator's reporting line, and role eligibility unused for ninety days is removed, since unexercised eligibility still widens the pool of accounts an attacker can target.
* **Sealed Break-Glass Accounts**: Emergency accounts that bypass the broker are stored in split custody, excluded from routine use, and configured to raise an alert on any sign-in followed by a mandatory credential reset, consistent with the logged break-glass approach defined in CySA Study Notes #028.
* **Separated and Recoverable Vault**: PAM administrators cannot check out production credentials for themselves without the same approval as everyone else, vault configuration changes require dual authorization, and the vault's encrypted, offline-recoverable backups are restored on schedule, because an unavailable vault can lock administrators out of the systems they must restore.

### 5. Conclusion
Privilege that must be requested, approved, and allowed to expire gives an intruder far less to steal than privilege that simply sits on an account, especially when automated intrusions can locate and use a standing credential within hours.

Brokered checkout, automatic rotation, and recorded sessions then tie every administrative action to a named person or agent and an approved reason, turning privileged activity into auditable Domain 5 evidence rather than a standing liability.

---
# CySA学習ノート #072

## 特権アクセス管理 — ジャストインタイム昇格統制、資格情報の保管庫管理、および記録される管理セッション

### サマリー・ダイジェスト
常設の管理者権限は侵入者にとって時間を問わず利用可能な資産であるため、本論文はCISSPドメイン5およびNIST SP 800-53のAC-6に基づき、常設の特権を承認済みの期限付き昇格へ置き換え、CySA学習ノート #030 の最小権限モデルを、攻撃者が最も狙うアカウントへ拡張します。

特権アカウントを発見して保管庫で管理し、管理者とAIエージェントには有効な権限ではなく適格性のみを持たせ、共有資格情報は記録されるセッションへ注入して使用後に更新し、保管庫自体は分離された管理と試験済みの復旧手順で統治します。

---
### 1. 常設管理者権限の露出
恒久的な特権が侵害の被害を拡大する理由:

* **常時有効なグループ所属**: ドメイン管理者やクラウド管理者のグループへ恒久的に所属するアカウントは、そのセッショントークンを窃取した攻撃者に、承認手続による歯止めもなく即座に全権を与えます。Palo Alto NetworksのUnit 42が2026年に調査した侵入事案では、攻撃者が指示したAIエージェントが10時間未満のうちにルート資格情報とクラウドの鍵に到達しており、常設の特権が使われていることに人間が気づく時間はありませんでした。
* **共有・管理されていないサービス資格情報**: 複数人が知る管理者パスワードや、何年も変更されずにスクリプトへ埋め込まれた資格情報は、操作を特定個人に帰属させることを不可能にします。また、対話的ログオン権限を持ちパスワードが無期限のサービスアカウントはほとんど点検されませんが、その弱い固定パスワードは、攻撃者がドメイン内に何らかの足場を得た時点でオフラインで復元され得ます。
* **クラウド管理基盤の権限の拡散**: 案件中の利便性のためにワイルドカードの操作権限を付与したクラウドの役割は、案件終了後も残ることが多く、その役割を引き受けるワークロード、利用者、自動化処理に、機能上必要な範囲をはるかに超える権限を与えます。

### 2. 常設特権ゼロのモデル
適格性、有効化、およびセッションの分離:

* **適格性として付与される期限付きの役割**: 管理者は役割に対する適格性のみを保持し、有効な権限は保持しません。有効化には理由の明記、新たな多要素認証、最上位の階層では第二承認者の承認が必要であり、1～8時間程度の固定時間の経過後に自動的に失効します。AIエージェントや自動化パイプラインにも同じ扱いを適用し、恒常的な管理者の役割ではなく、作業単位に限定された短命の資格情報を与えます。
* **特権アクセス端末と階層化**: 昇格したセッションは、電子メールもWeb閲覧も行わない堅牢化された端末からのみ開始されます。管理階層は分離され、ドメインコントローラで用いる資格情報が、フィッシングの不正ペイロードに取得され得る一般のサーバや業務端末に入力されることはありません。
* **基盤が管理するサービスIDと利用実績に基づく適正化**: サービスは、資格情報が自動的に生成・更新されるマネージドIDやグループ管理サービスアカウントのもとで稼働させます。クラウドの役割は点検期間中に実際に行使された権限と比較し、使用されていない操作を削除します。

### 3. 昇格申請の業務手順
発見、払出し、および使用後の資格情報更新:

* **特権アカウントの発見と登録**: ディレクトリ、クラウド、データベース、ネットワーク機器の管理者権限を持つアカウントを自動的に発見して保管庫へ登録し、保管庫の外で見つかった特権アカウントは指摘事項として扱います。
* **チケットを伴う申請、仲介払出し、および更新**: 管理者は変更またはインシデントのチケットを紐づけて特定の役割を特定の期間に限って申請し、PAMの仲介機構は共有資格情報を中継・記録されるセッションへ直接注入するため、担当者がパスワードを目にすることはありません。セッションが終了すると、保管庫は資格情報を更新します。
* **実行中セッションの統制**: 仲介機構は、ログ記録の無効化や新たな管理者アカウントの作成など、あらかじめ定めた高リスクのコマンドについて警報を発するか遮断します。セキュリティ運用部門は、承認されたチケットから逸脱した活動が見られるセッションを実行中に終了させることができます。

### 4. 特権操作の説明責任
記録の点検、緊急用アカウントの保管、および適格性の整理:

* **セッションの点検と適格性の整理**: 本番データやセキュリティ統制に触れたセッションの録画は、当該管理者の指揮系統外にいる点検者が抽出確認します。90日間使用されていない役割適格性は削除します。誰も行使しない適格性であっても、攻撃者が狙えるアカウントの範囲を広げるためです。
* **封印された緊急用アカウント**: 仲介機構を経由しない緊急用アカウントは分割保管とし、通常業務での使用を禁じます。CySA学習ノート #028 で定義した、ブレークグラス・アクセスの利用を記録するアプローチと整合する形で、サインインが発生した時点で警報を発し、使用後は資格情報の再設定を必須とします。
* **分離され復旧可能な保管庫**: PAM基盤を管理する担当者であっても、他の利用者と同じ承認を経ずに本番の資格情報を自ら払い出すことはできず、保管庫の設定変更には二重承認を必須とします。暗号化されたオフラインでも復旧可能なバックアップは定期的に復元を演習します。保管庫が利用できなくなると、管理者が復旧すべきシステムそのものから締め出されるおそれがあるためです。

### 5. 結論
申請・承認を経て期限とともに失効する特権は、単にアカウントに付与されたままの特権と比べ、侵入者が窃取できるものを大幅に減らし、自動化された侵入が数時間で常設の資格情報を見つけて使い得る今、その差はさらに大きくなります。

仲介払出し、自動更新、セッション記録によって、すべての管理操作が特定の個人またはエージェントと承認済みの理由に結び付けられ、特権アクセス管理は管理者の活動を常設の負債ではなく、ドメイン5の監査可能な証跡へと変えます。
