# CySA Study Notes #074

## Phishing-Resistant Authentication — FIDO2 Authenticator Assurance, WebAuthn Origin Binding, and Account Recovery Hardening

### Summary Digest
One-time codes and push approvals share a structural weakness, since anything a user can read, type, or approve can be relayed by a fake login page, and the social engineering patterns traced in CySA Study Notes #036 increasingly target exactly that gap.

FIDO2 credentials, specified by W3C WebAuthn and FIDO CTAP2, bind each signature to the real origin, and this paper deploys them against NIST SP 800-63B assurance levels under CISSP Domain 5 while hardening the enrollment, fallback, and recovery paths attackers target next.

---
### 1. Relayable Second Factors
Where Conventional MFA Still Yields to Phishing:

* **Adversary-in-the-Middle Proxies**: A reverse proxy placed between the victim and the real site forwards the password and one-time code in real time, then keeps the resulting session cookie, defeating SMS, TOTP, and email codes alike.
* **Push Fatigue and SIM Swaps**: Repeated approval prompts sent at inconvenient hours eventually produce an accidental or exasperated tap, and an attacker who persuades a mobile carrier to move the victim's number to a new SIM receives every SMS code from then on without touching the victim's device. Ordinary fatigue widens the opening: a 2026 study in the US journal PNAS found that among 11,218 employees of a US university, a simulated phishing email delivered on the Monday after the spring daylight saving time change was about 13 percent more likely to have its link clicked, while open and report rates stayed the same, so any control that depends on user vigilance weakens on predictable days.
* **Weak Recovery Channels**: An account whose lost-device process falls back to SMS or help-desk questions is only as strong as that fallback, regardless of the authenticator used day to day.

### 2. Origin-Bound Public Key Credentials
WebAuthn Ceremony and Assurance Mapping:

* **Origin-Bound Per-Site Key Pairs**: Registration creates a key pair unique to the relying party ID, the private key never leaves the authenticator, and during sign-in the browser includes the actual origin in the signed client data, so a credential registered for the genuine domain cannot produce a valid assertion for a look-alike domain.
* **User Verification and Backup Eligibility Flags**: The server requires the user-verified flag, meaning a PIN or biometric was checked locally, rather than a simple touch, and reads the backup eligibility and backup state flags so synchronized passkeys can be accepted for general access while device-bound keys are required for privileged roles.
* **Assurance Level Selection**: Hardware-bound, non-exportable authenticators with user verification meet NIST SP 800-63B AAL3, while synchronized passkeys are treated at AAL2 under SP 800-63-4, and each application's required level follows its data classification.

### 3. Enrollment and Migration Plan
Proofed Registration, Attestation Policy, and Factor Retirement:

* **Register Under Verified Identity With Attestation**: The first authenticator is enrolled only in person or through a session already verified at the target assurance level, since registering a key during a phished session would bind the attacker's device, and AAL3 populations have each authenticator's attestation and AAGUID checked against an allowlist of certified hardware models.
* **Migrate High-Risk Groups and Enforce by Policy**: Administrators, finance staff, and executives move first as the most frequent phishing targets, and conditional access rules require a FIDO2 credential for sensitive applications and administrative portals even if a weaker method remains registered.
* **Retire Phishable Factors Per Group**: Once a user has two registered FIDO2 authenticators, SMS, voice, and one-time-code enrollment are removed from that account so the weaker path cannot be selected during a phishing attempt.

### 4. Credential Lifecycle Supervision
Backup Authenticators, Recovery Controls, and Sign-In Telemetry:

* **Backup Authenticators and High-Assurance Recovery**: Every user holds a primary and a backup authenticator, and replacing all lost authenticators requires identity re-proofing equivalent to initial enrollment, a waiting period, and notification through previous contact channels. Recovery never relies on recognizing a voice or face on a call alone, since deepfake services now offer real-time fake video-call avatars to defeat such checks.
* **Inventory, Revocation, and Step-Up Sessions**: Each user's authenticators are listed with model and registration date, a reported loss triggers immediate revocation and review of recent sign-ins, and sensitive actions such as payment approval or privilege activation require a fresh WebAuthn assertion, limiting the value of any stolen session cookie.
* **Monitoring for Downgrade Attempts**: Sign-in logs are watched for users suddenly failing WebAuthn and requesting alternate methods, a pattern consistent with an attacker steering the victim toward a phishable fallback.

### 5. Conclusion
A second factor the user can read aloud or tap blindly can be relayed, whereas a signature bound to the real origin cannot be replayed on a fake one, which removes the user's judgment from the question of whether a site is genuine.

That protection extends only as far as the weakest path left open, so verified enrollment, removed fallbacks, deepfake-resistant recovery, and monitored downgrade attempts are what make phishing-resistant authentication a dependable Domain 5 control.

---
# CySA学習ノート #074

## フィッシング耐性認証 — FIDO2認証器の保証水準、WebAuthnによるオリジン結合、およびアカウント回復手続の堅牢化

### サマリー・ダイジェスト
ワンタイムコードとプッシュ承認は、利用者が読み取り、入力し、承認できるものはすべて偽のログイン画面によって中継され得るという構造的な弱点を共有しており、CySA学習ノート #036 で分析したソーシャルエンジニアリングの手口は、まさにこの欠落を突くようになっています。

W3C WebAuthnおよびFIDO CTAP2で規定されるFIDO2資格情報は各署名を正規のオリジンに結合し、本論文はCISSPドメイン5のもとNIST SP 800-63Bの保証水準に沿ってこれを導入するとともに、攻撃者が次に狙う登録、代替手段、回復の経路を堅牢化します。

---
### 1. 中継可能な第二要素
従来型多要素認証がなおフィッシングに屈する箇所:

* **中間者型プロキシ**: 被害者と正規サイトの間に置かれたリバースプロキシは、パスワードとワンタイムコードを即時に転送し、その結果得られたセッションCookieを保持します。SMS、TOTP、電子メールによるコードはいずれもこれを防げません。
* **プッシュ通知の承認疲れとSIMスワップ**: 不都合な時間帯に承認要求を繰り返し送りつけると、誤操作や根負けによる承認がいずれ発生します。また、携帯通信事業者を欺いて被害者の電話番号を新しいSIMへ移させた攻撃者は、被害者の端末に触れることなく、以後のSMSコードをすべて受け取ります。ふだんの疲れもすきまを広げます。アメリカの学術誌PNASに載った2026年の研究によると、アメリカのある大学の職員11,218人のうち、春のサマータイム切り替え直後の月曜日に模擬のフィッシングメールを受け取った人は、リンクを押す確率が約13％高く、開封や報告の割合は変わりませんでした。利用者の注意力に頼る統制は、予測できる日に弱まるということです。
* **脆弱な回復経路**: 端末紛失時の手続がSMSやヘルプデスクでの質問に依存するアカウントの強度は、日常的に使用する認証器にかかわらず、その代替経路の強度に等しくなります。

### 2. オリジンに結合された公開鍵資格情報
WebAuthnの認証手順と保証水準の対応:

* **オリジンに結合されたサイトごとの鍵ペア**: 登録時に依拠当事者IDごとに固有の鍵ペアが生成され、秘密鍵は認証器の外へ出ません。サインイン時にはブラウザが実際のオリジンを署名対象のクライアントデータに含めるため、正規ドメイン向けに登録された資格情報は類似ドメインに対して有効な署名を生成できません。
* **利用者検証とバックアップ適格性のフラグ**: サーバは単純な接触ではなく、PINまたは生体情報が端末内で確認されたことを示す利用者検証フラグを要求します。あわせてバックアップ適格性とバックアップ状態のフラグを読み取り、一般的なアクセスには同期型パスキーを認めつつ、特権的な役割には端末結合型の鍵を必須とします。
* **保証水準の選択**: 利用者検証を伴い、鍵を外部へ取り出せないハードウェア結合型の認証器はNIST SP 800-63BのAAL3を満たします。同期型パスキーはSP 800-63-4のもとでAAL2として扱い、各アプリケーションに求める水準はデータ分類に従って決定します。

### 3. 登録と移行の計画
本人確認済みの登録、認証器証明の方針、および旧要素の廃止:

* **本人確認済みの状態での登録と認証器証明**: 最初の認証器は、対面、または目標とする保証水準で既に検証済みのセッションを通じてのみ登録します。フィッシングされたセッション中に鍵を登録すると、攻撃者の端末が結合されてしまうためです。AAL3の対象者については、認証器の証明情報とAAGUIDを認定済みハードウェア機種の許可リストと照合します。
* **高リスク集団からの移行と方針による強制**: 管理者、経理担当者、役員はフィッシングの標的となる頻度が最も高いため最初に移行し、条件付きアクセスの規則により、弱い方式が登録されたまま残っていても、機微なアプリケーションと管理用ポータルにはFIDO2資格情報を必須とします。
* **利用者群ごとのフィッシング可能な要素の廃止**: 利用者がFIDO2認証器を2個登録した時点で、そのアカウントからSMS、音声通話、ワンタイムコードの登録を削除します。フィッシング攻撃の最中に弱い経路が選択される余地をなくすためです。

### 4. 資格情報ライフサイクルの監督
予備認証器、回復統制、およびサインイン記録:

* **予備認証器と高保証の回復手続**: すべての利用者は主認証器と予備認証器を保持し、紛失したすべての認証器を再発行するには、初回登録と同等の本人確認のやり直し、待機期間、従来の連絡経路への通知を必須とします。回復手続では、通話中の声や顔の確認だけに頼りません。ディープフェイクのサービスが、こうした確認を欺くリアルタイムの偽のビデオ通話アバターをすでに提供しているためです。
* **台帳、失効、および段階的な再認証**: 利用者ごとに登録済みの認証器を機種と登録日とともに一覧化し、紛失の報告があれば直ちに失効させて最近のサインインを点検します。支払承認や特権の有効化などの機微な操作には新たなWebAuthnの署名を求め、窃取されたセッションCookieの価値を限定します。
* **格下げ試行の監視**: WebAuthnに突然失敗し始め、代替手段を要求する利用者の挙動をサインイン記録から監視します。これは、攻撃者が被害者をフィッシング可能な代替経路へ誘導している状況と整合するパターンです。

### 5. 結論
利用者が読み上げたり無意識に押下したりできる第二要素は中継され得ますが、正規オリジンに結合された署名は偽サイト上で再利用できず、サイトが本物かどうかという問いから利用者の判断を取り除きます。

その保護が及ぶのは残された最も弱い経路までであるため、本人確認済みの登録、削除された代替手段、ディープフェイクに耐える回復手続、監視される格下げ試行こそが、フィッシング耐性認証をドメイン5の信頼できる統制にします。
