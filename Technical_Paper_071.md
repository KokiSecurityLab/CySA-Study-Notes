# CySA Study Notes #071

## Federated Identity — SAML and OIDC Assertion Validation, Relying-Party Hardening, and Federation Trust Lifecycle

### Summary Digest
Single sign-on, introduced in CySA Study Notes #008, concentrates authentication at one identity provider, so every relying party must verify not only the signature on an assertion or token but also what was signed, for whom, and until when.

Mapped to CISSP Domain 5 and NIST SP 800-63C-4, this paper specifies SAML 2.0 and OpenID Connect validation, extends the same rules to AI agents acting as OAuth clients, and treats signing keys, logout propagation, and issuance logs as an ongoing trust lifecycle.

---
### 1. Assertion Acceptance Weaknesses
Relying-Party Checks That Are Commonly Skipped:

* **XML Signature Wrapping**: A SAML parser that verifies a signature on one element but reads identity attributes from a different, unsigned element can be tricked into accepting attacker-supplied claims inside a legitimately signed response.
* **Unchecked Token Claims and Algorithms**: An OIDC client that validates the ID token signature but ignores the `aud`, `iss`, `exp`, or `nonce` claims, or accepts the `none` algorithm, will honor tokens issued for other applications or replayed from earlier sessions.
* **Sessions Outliving the Account**: Applications that create long-lived local sessions after federation keep granting access for hours or days after the identity provider has disabled the user, because nothing tells them the account is gone.

### 2. Validation Rules by Protocol
SAML Conditions, ID Token Claims, and Federation Assurance:

* **SAML Response Processing**: The relying party validates the signature against the certificate pinned from metadata, reads attributes only from the signed assertion, and enforces `Audience`, `Recipient`, `NotOnOrAfter`, and `InResponseTo` values while caching assertion IDs to refuse replays. Under NIST SP 800-63C-4, FAL2 adds protection against assertion injection, and FAL3 requires an authenticator bound to the subscriber at the relying party.
* **OIDC Authorization Code Flow with PKCE and Exact Redirects**: Clients use the authorization code flow with Proof Key for Code Exchange (RFC 7636), verify ID tokens against the provider's published JWKS with an allowlisted algorithm, and register redirect URIs as exact strings, as the OAuth 2.0 Security Best Current Practice in RFC 9700 requires, while confidential clients authenticate with private-key JWTs or mutual TLS instead of long-lived shared secrets.
* **AI Agents as OAuth Clients**: AI agents that call tools through the Model Context Protocol (MCP) follow the same discipline, since the MCP authorization specification requires OAuth 2.1 with PKCE and RFC 8707 resource indicators, so each token names the one server it was issued for, and it forbids an MCP server from passing a client's token through to an upstream API.

### 3. Relying-Party Onboarding Procedure
Metadata Exchange, Library Selection, and Negative Testing:

* **Exchange Signed Metadata and Use a Maintained Library**: Each new application is registered through metadata carrying entity identifiers, endpoints, and signing certificates, never a manually pasted certificate, and assertion parsing is delegated to a widely used, actively patched library configured for strict validation instead of hand-written XML or JWT handling.
* **Run Negative Test Cases Before Go-Live**: Test assertions with a wrong audience, expired timestamps, a stripped signature, a wrapped element, an unregistered redirect URI, and an `alg` value of `none` must all be rejected before the application is accepted into the federation.
* **Verify Deprovisioning End to End**: Relying-party sessions carry a maximum lifetime, and before go-live a test account is disabled at the identity provider to confirm that OpenID Connect Back-Channel Logout or SAML Single Logout ends the application's session within the agreed time.

### 4. Federation Trust Stewardship
Signing Key Protection, Rollover, and Tenant Visibility:

* **Hardware-Protected Signing Keys with Planned Rollover**: Whoever holds the identity provider's signing key can mint assertions for any user at every federated application, so the key resides in an HSM, is generated through the witnessed multi-party key ceremony defined in CySA Study Notes #049, and is rolled over by publishing the new certificate in metadata before activation.
* **Assertion Issuance Logging**: Every issued assertion is logged at the identity provider and correlated with relying-party sign-in logs, so tokens appearing at an application without a matching issuance record surface as forgery indicators.
* **Relying-Party Inventory and Change Control**: Every federated application and AI agent client is recorded with an owner, the attributes or scopes it receives, and its assurance level, owners reconfirm annually that it is still in use, and changes to trust settings, claim mappings, and signing algorithms follow documented approval against a recorded baseline.

### 5. Conclusion
A signed assertion protects nothing if the relying party validates the signature but not what was signed, for whom, and until when, which is why negative test cases and end-to-end deprovisioning checks come before any application is trusted.

Hardware-held signing keys, issuance logs correlated with sign-ins, and audience-bound tokens for every client, including the AI agents now joining federations, are what let one sign-in safely serve many applications under Domain 5.

---
# CySA学習ノート #071

## フェデレーテッドアイデンティティ — SAMLおよびOIDCアサーションの検証、依拠当事者の堅牢化、および連携信頼関係のライフサイクル

### サマリー・ダイジェスト
CySA学習ノート #008 で導入したシングルサインオンは認証を一つのIDプロバイダへ集約するため、各依拠当事者は、アサーションやトークンの署名だけでなく、何が、誰に向けて、いつまで有効として署名されたかまで検証しなければなりません。

本論文はCISSPドメイン5およびNIST SP 800-63C-4に対応づけ、SAML 2.0とOpenID Connectの検証を規定し、同じ規則をOAuthクライアントとして動作するAIエージェントにも適用するとともに、署名鍵、ログアウトの伝播、発行記録を継続的な信頼関係のライフサイクルとして扱います。

---
### 1. アサーション受理時の弱点
依拠当事者で省略されがちな検証:

* **XML署名ラッピング**: ある要素の署名を検証しながら、署名されていない別の要素から属性を読み取るSAMLパーサは、正規に署名された応答の内部に攻撃者が挿入した属性を受理してしまいます。
* **トークンの主張値と署名方式の未検証**: IDトークンの署名は検証しても`aud`、`iss`、`exp`、`nonce`の各主張値を確認しない、あるいは`none`方式を受け入れるOIDCクライアントは、他のアプリケーション向けに発行されたトークンや過去のセッションから再送されたトークンを受理します。
* **アカウントより長く存続するセッション**: 連携後に長期間有効なローカルセッションを作成するアプリケーションは、IDプロバイダが利用者を無効化した後も、数時間から数日にわたりアクセスを許し続けます。アカウントの消滅を伝える仕組みがないためです。

### 2. プロトコル別の検証規則
SAMLの条件要素、IDトークンの主張値、および連携保証レベル:

* **SAML応答の処理**: 依拠当事者は、メタデータから固定した証明書で署名を検証し、属性は署名済みアサーションからのみ読み取ります。`Audience`、`Recipient`、`NotOnOrAfter`、`InResponseTo`の各値を強制し、アサーションIDを保持して再送を拒否します。NIST SP 800-63C-4では、FAL2でアサーションの注入に対する保護が加わり、FAL3では依拠当事者において利用者に結合された認証器が求められます。
* **PKCEと完全一致のリダイレクトを伴うOIDC認可コードフロー**: クライアントはコード交換用証明鍵（PKCE、RFC 7636）を伴う認可コードフローを用い、許可リストに登録した署名方式に限定して、プロバイダが公開するJWKSでIDトークンを検証します。RFC 9700のOAuth 2.0セキュリティ最良実践が求めるとおり、リダイレクトURIは完全な文字列として登録し、機密クライアントは長期間固定の共有秘密ではなく、秘密鍵署名型JWTまたは相互TLSで認証します。
* **OAuthクライアントとしてのAIエージェント**: Model Context Protocol（MCP）を通じてツールを呼び出すAIエージェントにも同じ規律を適用します。MCPの認可仕様は、PKCEを伴うOAuth 2.1とRFC 8707のリソースインジケーターを必須としており、各トークンには発行先の一つのサーバーが明記されます。また、MCPサーバーがクライアントのトークンを上流のAPIへそのまま受け渡すことを禁じています。

### 3. 依拠当事者の登録手順
メタデータ交換、ライブラリ選定、および否定試験:

* **署名済みメタデータの交換と保守されたライブラリの採用**: 新規アプリケーションは、手作業で貼り付けた証明書ではなく、エンティティ識別子、エンドポイント、署名証明書を含むメタデータによって登録されます。アサーションの解析は、XMLやJWTの独自実装ではなく、広く利用され継続的に修正が提供されるライブラリに委ね、厳格な検証設定で運用します。
* **本番稼働前の否定試験**: 宛先の誤り、期限切れの時刻、署名の除去、要素のラッピング、未登録のリダイレクトURI、`alg`値`none`を含む試験用アサーションがすべて拒否されることを確認してから、アプリケーションを連携へ受け入れます。
* **利用停止の端から端までの検証**: 依拠当事者のセッションには最大有効期間を設け、本番稼働前にIDプロバイダ側で試験用アカウントを無効化して、OpenID ConnectのバックチャネルログアウトまたはSAMLシングルログアウトにより、合意した時間内にアプリケーション側のセッションが終了することを確認します。

### 4. 連携信頼関係の維持管理
署名鍵の保護、更新、および利用状況の可視化:

* **ハードウェアで保護された署名鍵と計画的な更新**: IDプロバイダの署名鍵を持つ者は、全連携アプリケーションに対して任意の利用者のアサーションを発行できます。そのため署名鍵はHSMに格納し、CySA学習ノート #049 で定義した立会いのもとでの複数人による鍵生成儀式で生成し、新しい証明書を有効化に先立ってメタデータで公開する形で更新します。
* **アサーション発行の記録**: 発行したすべてのアサーションをIDプロバイダで記録し、依拠当事者側のサインインログと突合します。対応する発行記録のないトークンがアプリケーションに現れた場合、偽造の兆候として検出されます。
* **依拠当事者の台帳と変更管理**: すべての連携アプリケーションとAIエージェントのクライアントを、責任者、受け取る属性またはスコープ、保証レベルとともに記録し、責任者は毎年、引き続き利用されていることを再確認します。信頼設定、属性の対応づけ、署名方式の変更は、記録済みの基準に照らした文書化された承認を経て行います。

### 5. 結論
依拠当事者が署名だけを検証し、何が、誰に向けて、いつまで有効として署名されたかを確認しなければ、署名済みアサーションは何も保護しません。だからこそ、アプリケーションを信頼する前に否定試験と利用停止の端から端までの確認を行います。

ハードウェアで保持された署名鍵、サインイン記録と突合される発行記録、そして連携に加わりつつあるAIエージェントを含むすべてのクライアントに対する宛先限定のトークンこそが、ドメイン5において一度のサインインで多数のアプリケーションを安全に利用可能にする条件です。
