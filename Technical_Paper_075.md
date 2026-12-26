# CySA Study Notes #075

## Access Recertification — Entitlement Review Campaigns, Separation-of-Duties Conflict Detection, and Closed-Loop Revocation

### Summary Digest
Permissions accumulate quietly as people change projects and departments, and the orphaned-account reconciliation in CySA Study Notes #054 cannot see the excess access held by people who stay or by service accounts, API keys, and AI agents that nobody thinks of as users.

Under CISSP Domain 5, NIST SP 800-53 AC-2, and SOX control expectations, this paper redesigns recertification around usage evidence, event-driven reviews, automatic separation-of-duties detection, revocation on silence, and removals confirmed in the target system.

---
### 1. Accumulated Entitlement Drift
How Excess Access Survives Existing Controls:

* **Privilege Creep on Transfer**: Staff moving between departments usually receive new access immediately while old access remains, because nobody requests removal of rights that still appear harmless.
* **Rubber-Stamp Approvals**: Managers presented with hundreds of cryptic entitlement names and no usage data tend to approve everything in one click, producing an audit record that certifies nothing.
* **Conflicting Rights in One Person**: A user able both to create a vendor and to approve payments to that vendor can commit fraud without collusion, and such combinations arise gradually from separate, individually reasonable grants.

### 2. Evidence-Driven Review Design
Reviewer Assignment, Context, and Conflict Rules:

* **Two Review Perspectives With Usage Context**: Managers certify whether each person still needs their access, application owners certify whether each entitlement in their system is still appropriately assigned, and every line item shows the entitlement in plain language, its last-used date, and whether peers in the same role hold it.
* **Separation-of-Duties Rule Set**: A maintained rule set of conflicting entitlement pairs, aligned with NIST SP 800-53 AC-5, is evaluated continuously, and any conflict requires either removal or a documented mitigating control such as secondary approval.
* **Coverage of Non-Human Identities and Disconnected Applications**: Every service account, API credential, and AI agent is assigned a human owner who certifies its scope in the same campaigns as user access, and an agent's entitlements are compared with those of the human role it serves, a mirroring approach ServiceNow's CTO reports is correct in about 80 percent of cases. Applications that cannot be integrated directly provide periodic entitlement extracts so their internal roles are reviewed rather than excluded.

### 3. Campaign Execution Cycle
Scoping, Decision Deadline, and Verified Removal:

* **Risk-Tiered Scope With Event-Driven Reviews**: Privileged roles and access to regulated data are reviewed quarterly and lower-risk applications semi-annually, while a department transfer or role change launches a targeted review of the person's prior access within thirty days instead of waiting for the next campaign.
* **Revoke on Silence and Confirm at the Source**: Line items left undecided after the deadline and one escalation are revoked automatically, and the identity platform then re-reads each target system, reopening any revocation that did not actually take effect.
* **Close Conflicts With Recorded Decisions**: Every separation-of-duties conflict found in the campaign ends either in removal or in an approved exception naming the mitigating control and its expiry, so no conflict remains open without an owner.

### 4. Review Quality Assurance
Approval Pattern Analysis, Evidence Retention, and Role Refinement:

* **Detecting Blanket Approvals and Self-Review**: Reviewers who approve every item within seconds, or whose revocation rate stays at zero across campaigns, are reported to the control owner, no one certifies their own access, and delegation of a review is logged and limited.
* **Retained Evidence and Program Metrics**: Each campaign's scope, decisions, timestamps, and removal confirmations are retained for external auditors, and revocation rates, completion timeliness, open exceptions, and the share of non-human identities with owners are reported each cycle.
* **Feeding Findings Into Role Design**: Entitlements repeatedly revoked from a role indicate that its baseline grants too much, and the role definition is corrected so the same excess is not reissued to the next hire.

### 5. Conclusion
A review in which managers approve everything is paperwork, not a control, and the difference lies in the usage evidence reviewers see and in extending that evidence to service accounts, API keys, and AI agents.

Silence treated as revocation, removals confirmed at the source, and measured review quality are what let a campaign leave the organization with less access than it started with, which is the only outcome that justifies recertification under Domain 5.

---
# CySA学習ノート #075

## アクセス再認定 — 権限点検キャンペーン、職務分掌違反の検出、および完結型の権限剥奪

### サマリー・ダイジェスト
権限は担当案件や部署の変更のたびに静かに蓄積しますが、CySA学習ノート #054 の孤立アカウント照合では、在籍者が保持する過剰な権限や、誰も利用者とはみなしていないサービスアカウント、APIキー、AIエージェントの権限は捉えられません。

本論文はCISSPドメイン5、NIST SP 800-53のAC-2、およびSOXの統制要件に基づき、利用実績という根拠、異動に連動した点検、職務分掌違反の自動検出、無回答時の剥奪、対象システムでの削除確認を軸として再認定を再設計します。

---
### 1. 蓄積する権限の逸脱
既存の統制をすり抜けて過剰権限が残存する経緯:

* **異動時の権限累積**: 部署を移る職員には新たなアクセス権が即座に付与される一方、旧来のアクセス権は残されがちです。無害に見える権限の削除を誰も申請しないためです。
* **形式的な一括承認**: 利用実績の情報もなく、意味の分かりにくい権限名を数百件提示された上長は、一度の操作ですべてを承認しがちです。その結果、何も認定していない監査記録だけが残ります。
* **同一人物への相反する権限の集中**: 取引先の登録と当該取引先への支払承認の双方を行える利用者は、共謀なしに不正を行えます。このような組み合わせは、個別には妥当な付与の積み重ねによって徐々に生じます。

### 2. 根拠に基づく点検の設計
点検者の割当、判断材料、および相反規則:

* **利用実績を伴う二つの観点による点検**: 上長は各人が引き続きそのアクセス権を必要としているかを、アプリケーション責任者は自システム内の各権限が引き続き適切に割り当てられているかを認定します。各項目には、平易な表現に置き換えた権限内容、最終利用日、同一役職の職員が同じ権限を保持しているかを表示します。
* **職務分掌規則集**: NIST SP 800-53のAC-5に沿って維持管理される相反権限の組み合わせ規則を継続的に評価します。違反が検出された場合は、権限の削除、または二次承認などの補完統制の文書化のいずれかを必須とします。
* **人以外のIDと非連携アプリケーションの網羅**: すべてのサービスアカウント、API資格情報、AIエージェントに人の責任者を割り当て、利用者のアクセスと同じキャンペーンの中でその範囲を認定させます。エージェントの権限は、そのエージェントが支援する人間の役割の権限と比較します。ServiceNowのCTOによれば、この模倣の考え方で約80％のケースは正しい設定になります。直接連携できないアプリケーションには権限の抽出データを定期的に提出させ、その内部の役割を除外せずに点検します。

### 3. キャンペーンの実施周期
対象範囲の設定、判断期限、および確認済みの削除:

* **リスク区分による対象設定と異動連動の点検**: 特権的な役割と規制対象データへのアクセスは四半期ごと、低リスクのアプリケーションは半年ごとに点検します。部署の異動や役割の変更があった場合は、次回のキャンペーンを待たず、その人物の従前のアクセス権を30日以内に対象とする個別の点検を開始します。
* **無回答時の剥奪と対象システムでの確認**: 期限を過ぎ、一度の督促を経ても判断されない項目は自動的に剥奪されます。そのうえでID管理基盤が各対象システムを再照会し、実際には反映されていない剥奪を再度処理対象として差し戻します。
* **記録された判断による違反の解消**: キャンペーンで検出された職務分掌違反はすべて、権限の削除、または補完統制と失効日を明記した承認済みの例外のいずれかで終結させ、責任者のいないまま残る違反をなくします。

### 4. 点検品質の保証
承認傾向の分析、証跡の保存、および役割定義の改善:

* **一括承認と自己点検の検出**: すべての項目を数秒で承認する点検者や、複数回のキャンペーンを通じて剥奪率が常にゼロの点検者は統制責任者へ報告されます。誰も自らのアクセス権を認定することはできず、点検を他者へ委任する場合は記録し制限します。
* **証跡の保存と計画全体の指標**: 各キャンペーンの対象範囲、判断、時刻、削除確認の結果を外部監査人のために保存し、剥奪率、完了の適時性、未解消の例外の件数、責任者が割り当てられた人以外のIDの割合を周期ごとに報告します。
* **所見の役割設計への反映**: 特定の役割から繰り返し剥奪される権限は、その役割の標準付与が過大であることを示します。役割定義を修正し、同じ過剰権限が次の採用者に再付与されないようにします。

### 5. 結論
上長がすべてを承認するだけの点検は書類作業に過ぎず統制ではなく、両者の差は、点検者に提示される利用実績という根拠と、その根拠をサービスアカウント、APIキー、AIエージェントにまで広げることにあります。

無回答を剥奪として扱い、対象システムで削除を確認し、点検の品質を測定することで、再認定キャンペーンの終了時に組織が保持するアクセス権は開始時より少なくなり、それこそがドメイン5において再認定を行う唯一の意義となります。
