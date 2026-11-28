# Koki's Technical Paper #069

## DNS Security — DNSSEC Validation and Protective Resolution, Encrypted Resolver Transport, and Key Rollover Oversight

### Summary Digest
Name resolution is treated here as a CISSP Domain 4 control surface, where DNSSEC validation (RFC 4033–4035) lets a resolver prove that an answer was signed by the zone owner and unaltered in transit.

Protective filtering at the enterprise resolver, DNS over TLS or HTTPS toward that resolver, and monitored key rollovers close the gaps that signatures alone leave open.

---
### 1. Unauthenticated Answer Exposure
Entry Points for Forged or Observed Responses:

* **Cache Poisoning Against Non-Validating Resolvers**: A resolver that accepts any response matching the query ID and source port can be fed a forged record, an attack class publicly detailed in 2008, and will then serve that record to every client until its TTL expires.
* **Plaintext Queries on Untrusted Networks**: Classic DNS over UDP port 53 exposes every queried hostname to anyone on the path, which reveals browsing and service dependencies even when the application traffic itself is encrypted.
* **Resolver Bypass by Embedded Clients**: Browsers or applications configured with their own external DNS-over-HTTPS provider route lookups around the enterprise resolver, so blocklists and query logging no longer see that traffic.

### 2. Chain-of-Trust Validation Model
Signed Records, Delegation Signer Links, and Filtering Policy:

* **RRSIG, DNSKEY, and DS Relationships**: Each signed record set carries an RRSIG produced with the zone's key; the resolver checks it against the zone's DNSKEY, whose hash must match the DS record published by the parent zone, repeating upward to the configured root trust anchor.
* **Bogus Answers Fail Closed**: A validating resolver returns SERVFAIL when a signature chain breaks instead of passing an unverifiable answer to the client, and sets the AD flag only when validation succeeds.
* **Protective DNS Policy Layer**: Response Policy Zones on the enterprise resolver block or redirect lookups for domains appearing in vetted threat feeds, and query logs are forwarded to the SIEM described in Technical Paper #002 for correlation.

### 3. Resolver Hardening Rollout
Validation Activation, Transport Encryption, and Egress Restriction:

* **Enable Validation in Monitor Mode First**: Validation is switched on while SERVFAIL counts are tracked per domain, so misconfigured external zones are identified before enforcement affects users.
* **Encrypt Stub-to-Resolver Traffic**: Managed endpoints are configured to reach the enterprise resolver over DNS over TLS (RFC 7858) or DNS over HTTPS (RFC 8484), protecting query confidentiality on hostile networks without surrendering visibility.
* **Block Direct External Resolution**: Perimeter rules deny outbound port 53 and 853 traffic from anything other than the approved resolvers, and known public DoH endpoints are blocked, closing the bypass path identified in Section 1.

### 4. Key Rollover and Exception Oversight
Signature Expiry, Negative Trust Anchors, and Signing Key Custody:

* **Signature Expiry Monitoring for Owned Zones**: RRSIG expiration dates and DS publication status are tracked for every zone the organization signs, since an expired signature makes the entire zone unresolvable for validating resolvers worldwide.
* **Time-Limited Negative Trust Anchors**: When a third-party zone breaks its own chain of trust, a negative trust anchor (RFC 7646) may be applied only with a ticket reference and an expiry date, so a temporary exemption cannot silently become permanent.
* **Separated Custody of Key-Signing Keys**: Key-signing keys are held in a hardware security module with rollover following the timing guidance in RFC 7583, while zone-signing keys rotate more frequently under operational control.

### 5. Conclusion
DNSSEC proves where an answer came from but hides nothing, while encrypted transport hides queries but proves nothing about the answer.

Running both at a single enterprise resolver, with protective filtering and watched key expiry, gives Domain 4 one enforceable point for resolution integrity, one place where a forged answer is rejected and a lookup that tries to bypass policy is blocked.

---
# テクニカルペーパーシリーズ #069

## DNSセキュリティ — DNSSEC検証と防御的名前解決、リゾルバ通信の暗号化、および鍵更新の監督

### サマリー・ダイジェスト
本論文は名前解決をCISSPドメイン4の統制対象として扱い、DNSSEC検証（RFC 4033～4035）により、応答がゾーン管理者によって署名され、経路上で改変されていないことをリゾルバが立証できる構成を示します。

組織内リゾルバでの防御的フィルタリング、同リゾルバまでのDNS over TLS／HTTPSによる暗号化、および鍵更新の監視によって、署名だけでは残る欠落を補います。

---
### 1. 未認証応答への露出
偽造応答と盗聴の侵入経路:

* **非検証リゾルバに対するキャッシュポイズニング**: 問い合わせIDと送信元ポートが一致する応答を無条件に受理するリゾルバは、2008年に広く公表された攻撃手法のとおり偽造レコードを注入され得ます。注入されたレコードはTTLが満了するまで全クライアントへ配信されます。
* **信頼できない網上での平文問い合わせ**: UDPポート53を用いる従来型DNSは、問い合わせたホスト名を経路上の第三者へすべて露出させます。アプリケーション通信自体が暗号化されていても、閲覧先や依存サービスが判明してしまいます。
* **組み込みクライアントによるリゾルバ迂回**: 独自の外部DNS over HTTPS事業者を設定したブラウザやアプリケーションは、組織内リゾルバを経由せずに名前解決を行うため、遮断リストや問い合わせログがその通信を捕捉できなくなります。

### 2. 信頼連鎖に基づく検証モデル
署名レコード、委任署名者の連結、および遮断方針:

* **RRSIG・DNSKEY・DSの関係**: 署名済みの各レコードセットにはゾーン鍵で生成されたRRSIGが付与されます。リゾルバはこれをゾーンのDNSKEYで検証し、そのハッシュ値が親ゾーンの公開するDSレコードと一致することを確認します。この照合を、設定済みのルートトラストアンカーに到達するまで上位へ繰り返します。
* **不正応答の閉鎖側失敗**: 検証リゾルバは署名連鎖が破綻した場合、検証不能な応答をクライアントへ渡さずSERVFAILを返し、検証に成功した場合に限りADフラグを設定します。
* **防御的DNS方針層**: 組織内リゾルバ上のResponse Policy Zoneが、精査済みの脅威情報に掲載されたドメインへの問い合わせを遮断または転送します。問い合わせログは相関分析のため、テクニカルペーパーシリーズ #002 で述べたSIEMへ送信されます。

### 3. リゾルバ堅牢化の展開
検証の有効化、通信路暗号化、および外部解決の制限:

* **監視モードでの検証先行有効化**: ドメインごとのSERVFAIL件数を追跡しながら検証を有効化し、設定不備のある外部ゾーンを、強制適用が利用者に影響する前に特定します。
* **端末とリゾルバ間の通信暗号化**: 管理端末はDNS over TLS（RFC 7858）またはDNS over HTTPS（RFC 8484）で組織内リゾルバへ接続するよう構成され、敵対的な網上でも問い合わせの機密性を保ちつつ、組織側の可視性を維持します。
* **外部への直接名前解決の遮断**: 境界規則により、承認済みリゾルバ以外からのポート53およびポート853への発信を拒否し、既知の公開DoHエンドポイントも遮断します。これにより第1節で特定した迂回経路を閉じます。

### 4. 鍵更新と例外措置の監督
署名期限、否定トラストアンカー、および署名鍵の保管:

* **自組織ゾーンの署名期限監視**: 組織が署名するすべてのゾーンについて、RRSIGの有効期限とDSの公開状況を追跡します。署名が失効すると、世界中の検証リゾルバからゾーン全体が名前解決不能となるためです。
* **期限付きの否定トラストアンカー**: 第三者ゾーンが自らの信頼連鎖を破綻させた場合、否定トラストアンカー（RFC 7646）は、チケット番号と失効日を付した場合に限り適用されます。一時的な免除が黙って恒久化することを防ぎます。
* **鍵署名鍵の分離保管**: 鍵署名鍵はハードウェアセキュリティモジュールに保管され、RFC 7583の時期指針に従って更新されます。ゾーン署名鍵は運用部門の管理下で、より短い周期により更新されます。

### 5. 結論
DNSSECは応答の出所を証明しますが何も秘匿せず、暗号化通信は問い合わせを秘匿しますが応答の真正性は何も証明しません。

両者を単一の組織内リゾルバで併用し、防御的フィルタリングと署名期限の監視を加えることで、ドメイン4における名前解決の完全性を一箇所で強制でき、そこでは偽造された応答が拒否され、方針を迂回しようとする問い合わせが遮断されます。
