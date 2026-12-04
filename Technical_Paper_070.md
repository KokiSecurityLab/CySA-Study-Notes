# CySA Study Notes #070

## Routing Security — RPKI Route Origin Validation, ROA Issuance Discipline, and Inter-Domain Hijack Response

### Summary Digest
BGP still accepts most route announcements on trust, so this paper applies the Resource Public Key Infrastructure (RFC 6480) under CISSP Domain 4, letting address holders publish signed Route Origin Authorizations (ROAs) that state which Autonomous System may originate each prefix.

Border routers performing route origin validation (RFC 6811) discard announcements that contradict those authorizations, while session protection, prefix filtering, and hijack monitoring tied to the incident process in CySA Study Notes #033 cover what origin validation cannot see.

---
### 1. Unverified Origin Announcements
How Illegitimate Routes Propagate Between Networks:

* **Origin Hijacking**: BGP speakers accept a prefix announcement from a neighbor largely on trust, so a network announcing address space it does not hold can attract traffic intended for the legitimate owner, as seen in the widely reported 2008 incident that made a major video platform unreachable worldwide.
* **More-Specific Prefix Capture**: Because routers prefer the longest matching prefix, an announcement of a /24 inside a legitimately announced /22 wins path selection even when the shorter prefix carries a valid origin, pulling traffic away without competing on path length.
* **Route Leaks and Unfiltered Customer Announcements**: A customer network that re-advertises routes learned from one provider to another can pull transit traffic through a path never intended to carry it, and a provider that accepts any prefix a customer announces without checking registry data lets a single misconfigured or compromised router inject bogus routes into the global table.

### 2. Cryptographic Origin Attestation
ROA Content, Validation States, and Router Delivery:

* **Route Origin Authorizations and Validation States**: A ROA, signed under the certificate the Regional Internet Registry issued for the address block, states which Autonomous System may originate a prefix and the maximum length it may announce, and route origin validation classifies each received route as Valid, Invalid, or NotFound so policy can drop Invalid routes while still accepting routes from unsigned space.
* **Relying-Party Separation**: Validator software fetches and verifies RPKI objects outside the router, then passes validated ROA payloads to border routers over the RPKI-to-Router protocol (RFC 8210), keeping cryptographic processing off the forwarding plane.
* **Session-Level Protection**: The Generalized TTL Security Mechanism (RFC 5082) rejects BGP packets that did not originate from a directly connected neighbor, and the TCP Authentication Option (RFC 5925) authenticates each segment of the session, protecting the channel that carries routing information.

### 3. Border Enforcement Deployment
ROA Creation, Validator Redundancy, and Invalid-Route Rejection:

* **Publish ROAs for Owned Space First**: Every prefix the organization announces receives a ROA with the maximum length set to the exact announced length, following RFC 9319, so an attacker cannot exploit a loose maximum length with a forged more-specific route.
* **Reject Invalid Routes Through Redundant Validators**: At least two independently hosted validators feed each border router and alert when their data becomes stale, while import policy on transit, peering, and customer sessions drops Invalid routes alongside prefix filters built from Internet Routing Registry data and BCP 38 source-address filtering on customer-facing interfaces.
* **Harden Each BGP Session**: External sessions are configured with GTSM, TCP-AO where the peer supports it, and maximum-prefix limits that tear down a session receiving far more routes than expected, containing the damage from a peer's leak.

### 4. Routing Integrity Stewardship
ROA Currency, Hijack Alerting, and Residual Path Risk:

* **ROA Lifecycle Tied to Address Changes**: Any renumbering, new upstream provider, or DDoS scrubbing arrangement that alters the originating AS triggers a ROA update before the announcement changes, and the resource certificate and each ROA are tracked for expiry, since stale or lapsed objects either make the organization's own routes Invalid or silently remove protection.
* **External Hijack Monitoring and MANRS Coordination**: Public BGP route collectors are watched for unexpected origins or more-specific announcements of owned prefixes, an alert opens a case under the incident process in CySA Study Notes #033, and accurate operational contacts are kept in registry and peering databases, consistent with the MANRS actions, so other networks can reach the organization during an incident.
* **Documented Limits of Origin Validation**: Route origin validation cannot detect an attacker who forges the correct origin AS at the end of a false path, so that residual exposure is recorded in the risk register. Autonomous System Provider Authorization (ASPA) is designed to close that gap and to detect route leaks; although its verification procedure is still an IETF draft, ARIN and RIPE NCC already accept ASPA objects in production, so the organization can register its provider set ahead of standardization.

### 5. Conclusion
RPKI changes only one part of BGP's trust model, whether the origin network may announce a prefix, yet that single check stops the most common hijacks once owned prefixes are signed with exact maximum lengths and Invalid routes are dropped at every external session.

Pairing it with GTSM and TCP-AO session protection, registry-based filters, and early ASPA registration, consistent with CISSP Domain 4, turns one cryptographic check into a control whose remaining path risk is documented rather than assumed away.

---
# CySA学習ノート #070

## ルーティングセキュリティ — RPKIによる経路起点検証、ROA発行の規律、およびドメイン間経路乗っ取りへの対応

### サマリー・ダイジェスト
BGPは現在も経路広告の大半を信頼に基づいて受理しているため、本論文はCISSPドメイン4の観点からリソース公開鍵基盤（RPKI、RFC 6480）を適用し、各プレフィックスを起点として広告できる自律システムを明記した署名付きの経路起点認可（ROA）を、アドレス保有者が公開できるようにします。

経路起点検証（RFC 6811）を行う境界ルータはこれらの認可と矛盾する広告を破棄し、起点検証では捉えられない部分は、セッション保護、プレフィックスフィルタリング、およびCySA学習ノート #033 のインシデント対応と結びついた乗っ取り監視によって補います。

---
### 1. 未検証の起点広告
不正経路がネットワーク間へ伝播する仕組み:

* **起点の乗っ取り**: BGP話者は隣接ネットワークからのプレフィックス広告を概ね信頼に基づいて受理します。そのため、保有していないアドレス空間を広告したネットワークが、正規の保有者宛ての通信を引き寄せることがあり得ます。2008年に大手動画配信基盤が世界的に到達不能となった、広く報道された事例がこれに該当します。
* **より詳細なプレフィックスによる奪取**: ルータは最長一致のプレフィックスを優先するため、正規に広告された/22の内側にある/24の広告は、短いプレフィックス側の起点が正当であっても経路選択で優先され、経路長で競うことなく通信を奪います。
* **経路漏洩と検査されない顧客経路**: ある上位事業者から学習した経路を別の上位事業者へ再広告する顧客ネットワークは、本来想定されていない経路へ中継通信を引き込みます。また、顧客が広告するプレフィックスを登録情報と照合せずに受理する事業者は、設定不備または侵害された一台のルータによって、偽の経路を世界の経路表へ注入されることを許してしまいます。

### 2. 暗号による起点証明
ROAの記載内容、検証状態、およびルータへの配信:

* **経路起点認可（ROA）と検証状態**: ROAは、地域インターネットレジストリが当該アドレスブロックに対して発行した証明書のもとで署名され、どの自律システムがそのプレフィックスを起点として広告できるか、および広告可能な最大長を明記します。経路起点検証は受信した各経路をValid、Invalid、NotFoundのいずれかに分類し、Invalidの経路を破棄しつつ、未署名のアドレス空間の経路は引き続き受理する方針を可能にします。
* **検証機能の分離**: 検証ソフトウェアはルータの外部でRPKIオブジェクトを取得・検証し、検証済みのROA情報をRPKI-to-Routerプロトコル（RFC 8210）で境界ルータへ渡します。これにより暗号処理を転送処理から切り離します。
* **セッション単位の保護**: 汎用TTLセキュリティ機構（GTSM、RFC 5082）は直接接続された隣接装置以外から届いたBGPパケットを拒否し、TCP認証オプション（TCP-AO、RFC 5925）はセッションの各セグメントを認証して、経路情報を運ぶ通信路そのものを保護します。

### 3. 境界での強制適用の展開
ROAの作成、検証基盤の冗長化、およびInvalid経路の拒否:

* **自組織アドレス空間のROA公開を優先**: 組織が広告するすべてのプレフィックスに対し、RFC 9319に従って最大長を実際の広告長と一致させたROAを発行します。緩い最大長を悪用した、より詳細な偽装経路の余地を与えないためです。
* **冗長化された検証基盤によるInvalid経路の拒否**: 独立して運用される2系統以上の検証基盤が各境界ルータへ情報を供給し、データが古くなった時点で警報を発します。中継、ピアリング、顧客の各セッションの受信方針ではInvalid経路を破棄し、インターネットルーティングレジストリの登録情報から生成したプレフィックスフィルタと、顧客向けインターフェースでのBCP 38送信元アドレス検査を併用します。
* **各BGPセッションの堅牢化**: 外部セッションにはGTSM、相手が対応する場合はTCP-AO、そして想定を大きく超える経路を受信した際にセッションを切断する最大プレフィックス数の制限を設定し、相手側の経路漏洩による被害を封じ込めます。

### 4. 経路完全性の維持管理
ROAの鮮度、乗っ取り警報、および残存する経路上の危険:

* **アドレス変更と連動したROAの更新**: アドレスの再割り当て、新たな上位事業者の追加、DDoS防御事業者への経路切替など、起点ASが変わる変更では、広告の変更前にROAを更新します。あわせて、リソース証明書と各ROAの有効期限を追跡します。古いROAは自組織の経路をInvalidにし、失効したオブジェクトは気づかれないまま保護を失わせるためです。
* **外部からの乗っ取り監視とMANRSに基づく連携**: 公開されたBGP経路収集基盤を監視し、自組織プレフィックスについて想定外の起点や、より詳細な広告を検知します。警報発生時はCySA学習ノート #033 のインシデント対応手順に基づき事案を起票します。また、MANRSの行動と整合する形で登録機関とピアリング情報のデータベースに正確な運用連絡先を掲載し、インシデント時に他のネットワークが連絡できるようにします。
* **起点検証の限界の文書化**: 経路起点検証は、偽の経路の末端に正しい起点ASを偽装した攻撃を検知できないため、この残存リスクはリスク登録簿に記録されます。ASプロバイダ認可（ASPA）はこの欠落を補い、経路漏洩も検知するよう設計されています。その検証手順はまだIETFのドラフト段階ですが、ARINとRIPE NCCはすでに本番環境でASPAオブジェクトの登録を受け付けているため、組織は標準化に先立って自らの上位事業者を登録できます。

### 5. 結論
RPKIが変えるのはBGPの信頼モデルのうち、起点ネットワークが当該プレフィックスを広告する権限を持つかという一点のみですが、自組織のプレフィックスが厳密な最大長で署名され、すべての外部セッションでInvalid経路が破棄されていれば、その一点の確認だけで代表的な乗っ取りを防げます。

GTSMとTCP-AOによるセッション保護、登録情報に基づくフィルタ、そして早期のASPA登録を組み合わせることは、CISSPドメイン4に沿いつつ、この単一の暗号検証を、残存する経路上のリスクが見過ごされるのではなく文書化された統制へと変えます。
