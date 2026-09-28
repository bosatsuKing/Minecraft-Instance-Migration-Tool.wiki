<html><body>
<!--StartFragment--><html><head></head><body><h1><span>Getting Started</span></h1><p><span>このページでは、Minecraft Instance Migration Tool を使って</span><br><span>旧Minecraftインスタンスから新しいインスタンスへデータを移行する基本的な流れを説明します。</span></p><blockquote><p><span>[!IMPORTANT]</span><br><span>現在は </span><strong><span>v1.0リリース前</span></strong><span>です。</span></p><p><span>Phase 4.6までのmigration機能は実装済みですが、Installer / Release packageはPhase 5.0で整備予定です。</span></p><p><span>正式なStable ReleaseはPhase 5.1の最終検証後に予定しています。</span></p></blockquote><div><hr></div><h2><span>Migration flow</span></h2><p><span>基本的な操作フローは次のとおりです。</span></p><pre><code><span>Select Source
    ↓
Select Destination
    ↓
Inspect
    ↓
Choose migration items
    ↓
Apply choices
    ↓
Preview
    ↓
Select Safety Workspace
    ↓
Check Capacity
    ↓
Confirm
    ↓
Execute
    ↓
Verify
    ↓
Migration Report</span></code></pre><p><span>Replaceが必要な場合は、実際の書き込み前にBackupが作成されます。</span></p><div><hr></div><h1><span>Before you begin</span></h1><p><span>移行前に、SourceとDestinationの役割を確認してください。</span></p><h2><span>Source</span></h2><p><strong><span>現在使用しているMinecraftインスタンス</span></strong><span>です。</span></p><p><span>ここから設定やResource Packなどのデータを読み取ります。</span></p><h2><span>Destination</span></h2><p><strong><span>移行先となる新しいMinecraftインスタンス</span></strong><span>です。</span></p><p><span>SourceとDestinationを逆に指定しないよう注意してください。</span></p><blockquote><p><span>[!TIP]</span><br><span>初めて使用する場合は、重要なMinecraft環境ではなく、テスト用インスタンスで一度操作を確認することを推奨します。</span></p></blockquote><div><hr></div><h1><span>1. Select Source</span></h1><p><span>Source欄から旧Minecraftインスタンスのフォルダーを選択します。</span></p><p><span>ツールは選択したroot直下から、既知のmigration candidateを読み取り専用でInspectionします。</span></p><p><span>現在認識する候補:</span></p>
Candidate | Type
-- | --
options.txt | File
config | Directory
resourcepacks | Directory
shaderpacks | Directory
schematics | Directory
saves | Directory
screenshots | Directory
XaeroWaypoints | Directory
XaeroWorldMap | Directory
itemscroller | Directory
g4mespeed | Directory

<p><code><span>Replace</span></code><span> は単純な上書きではありません。</span></p><pre><code><span>Backup
  ↓
Backup Revalidation
  ↓
Live Revalidation
  ↓
Replace
  ↓
Independent Verification</span></code></pre><p><span>という安全フローを通ります。</span></p><p><span>現在 </span><code><span>Merge</span></code><span> は実装していません。</span></p><div><hr></div><h1><span>6. Apply choices</span></h1><p><span>Include / ExcludeやSkip / Replaceを変更したら、</span></p><p><strong><span>Apply choices</span></strong></p><p><span>を実行します。</span></p><p><span>これにより現在のInspection結果をもとにMigrationPlanとPreviewが再構築されます。</span></p><p><span>Choice変更だけでSource / Destinationを再Inspectionしたり、データを書き換えたりはしません。</span></p><div><hr></div><h1><span>7. Review the Preview</span></h1><p><span>Previewでは、実行予定のMigrationPlanを確認します。</span></p><p><span>実際のwriteはまだ発生しません。</span></p><p><span>確認するポイント:</span></p><ul><li><p><span>Copy予定のcandidate</span></p></li><li><p><span>Replace予定のcandidate</span></p></li><li><p><span>Skip対象</span></p></li><li><p><span>Excluded対象</span></p></li><li><p><span>unresolved conflict</span></p></li><li><p><span>Backupの必要性</span></p></li></ul><p><span>未解決のConflictやBlockerがある場合、Migrationは開始できません。</span></p><div><hr></div><h1><span>8. Select a Safety Workspace</span></h1><p><span>実行前に </span><strong><span>Safety Workspace</span></strong><span> を指定します。</span></p><p><span>Safety Workspaceは、Migration処理そのものとは別に、</span></p><ul><li><p><span>durable execution journal</span></p></li><li><p><span>Replace時のBackup</span></p></li><li><p><span>recoveryに必要なevidence</span></p></li></ul><p><span>を保存するために使用します。</span></p><p><span>Migration失敗時の復旧判断に関係する重要な領域です。</span></p><div><hr></div><h1><span>9. Check Capacity</span></h1><p><span>Safety Workspaceを指定したら、</span></p><p><strong><span>Check Capacity</span></strong></p><p><span>を実行します。</span></p><p><span>Capacity Preflightでは、</span></p><pre><code><span>Copy size
+
Replace write size
+
Backup size
+
Safety margin</span></code></pre><p><span>をもとに必要容量を評価します。</span></p><p><span>DestinationとSafety Workspaceが同一volumeの場合は、必要容量を同じdisk上で合算します。</span></p><p><span>SUBSTなどのaliasもcanonical volume identityを使って判定します。</span></p><p><span>Capacity Statusが </span><strong><span>Ready</span></strong><span> になるまでExecuteは有効になりません。</span></p><div><hr></div><h1><span>10. Confirm the migration</span></h1><p><span>Migration開始前には確認ダイアログが表示されます。</span></p><p><span>ここで、</span></p><ul><li><p><span>Copy件数</span></p></li><li><p><span>Replace件数</span></p></li><li><p><span>Skip件数</span></p></li><li><p><span>Backupの必要性</span></p></li><li><p><span>Source</span></p></li><li><p><span>Destination</span></p></li></ul><p><span>をもう一度確認してください。</span></p><p><span>確認するまでfilesystemへのMigration writeは開始されません。</span></p><div><hr></div><h1><span>11. Execute</span></h1><p><span>確認後、Migrationを実行します。</span></p><p><span>実行時にはPreview時点の情報だけを信用せず、Source / Destinationを再検証します。</span></p><pre><code><span>Live Revalidation
    ↓
Durable Started
    ↓
Copy / Replace
    ↓
Independent Verification
    ↓
Durable Applied</span></code></pre><p><span>SourceがPreview後に変更されていた場合など、安全性を確認できない状態では処理を継続しません。</span></p><div><hr></div><h1><span>12. Verification</span></h1><p><span>Copy / Replaceの戻り値だけではMigration成功とは判定しません。</span></p><p><span>書き込み後に独立したverificationを実施します。</span></p><p><span>Sourceが処理中に変化していた場合:</span></p><p><code><span>SourceChanged</span></code></p><p><span>SourceとDestinationが一致しない場合:</span></p><p><code><span>VerificationMismatch</span></code></p><p><span>として扱われます。</span></p><div><hr></div><h1><span>13. Migration Report</span></h1><p><span>Migration終了後は </span><strong><span>Migration Report</span></strong><span> を確認できます。</span></p><p><span>ReportではMigration全体を、</span></p><ul><li><p><span>Completed</span></p></li><li><p><span>Cancelled</span></p></li><li><p><span>Blocked</span></p></li><li><p><span>RecoveryRequired</span></p></li><li><p><span>Recovered</span></p></li><li><p><span>GuardRejected</span></p></li><li><p><span>Failed</span></p></li><li><p><span>Uncertain</span></p></li></ul><p><span>などのtyped outcomeとして確認できます。</span></p><p><span>Reportは読み取り専用で、MigrationやRollbackを実行する権限は持ちません。</span></p><div><hr></div><h1><span>If something goes wrong</span></h1><p><span>Migrationが正常終了しなかった場合でも、すぐに同じMigrationを再実行しないでください。</span></p><p><span>状態によっては、</span></p><pre><code><span>RecoveryRequired</span></code></pre><p><span>となり、durable journalとBackupを使ったRecovery Diagnosisが必要になります。</span></p><p><span>Rollback可能と判定された場合でも、自動的には実行されません。</span></p><p><span>ユーザーによる明示的な確認後にのみguarded rollbackを開始します。</span></p><p><span>詳しくは:</span></p><ul><li><p><span>[[Backup and Recovery]]</span></p></li><li><p><span>[[Troubleshooting]]</span></p></li><li><p><span>[[Safety Model]]</span></p></li></ul><p><span>を参照してください。</span></p><div><hr></div><h1><span>Special migration rule</span></h1><p><span>旧ModPackTransfer互換のmigration ruleとして、</span></p><p><code><span>hanemod-client.json</span></code></p><p><span>はmigration対象から除外されます。</span></p><p><span>このruleはdirectory candidateの全階層に適用されます。</span></p><p><span>Destination側に既存の除外対象fileが存在する場合、Replace時でも可能な限り保持されます。</span></p><p><span>詳しくは:</span></p><ul><li><p><span>[[Migration Rules]]</span></p></li><li><p><span>[[ModPackTransfer Compatibility]]</span></p></li></ul><p><span>を参照してください。</span></p><div><hr></div><h1><span>What this tool does not guarantee</span></h1><p><span>Minecraft Instance Migration Toolは、filesystem上のデータを安全にMigrationすることを目的としています。</span></p><p><span>次の互換性までは判定しません。</span></p><ul><li><p><span>Minecraft version compatibility</span></p></li><li><p><span>Fabric / Forge / NeoForge等のLoader compatibility</span></p></li><li><p><span>MOD version compatibility</span></p></li><li><p><span>MOD config compatibility</span></p></li><li><p><span>World compatibility</span></p></li></ul><blockquote><p><span>[!WARNING]</span><br><strong><span>Migrationが正常完了したことと、新しいMinecraft環境でそのデータが正常に利用できることは別です。</span></strong></p></blockquote><div><hr></div><h1><span>Next steps</span></h1><p><span>基本操作を理解したら、次のページを参照してください。</span></p><ul><li><p><span>[[Migration Guide]] — Migration操作の詳細</span></p></li><li><p><span>[[Migration Rules]] — Candidate / Recommended / exclusion rule</span></p></li><li><p><span>[[Capacity Preflight]] — 容量判定</span></p></li><li><p><span>[[Backup and Recovery]] — Backup / Recovery / Rollback</span></p></li><li><p><span>[[Safety Model]] — このツールの安全設計</span></p></li><li><p><span>[[Troubleshooting]] — 問題発生時</span></p></li><li><p><span>[[FAQ]] — よくある質問</span></p></li></ul><div><hr></div><p><span>← [[Home]]</span></p></body></html><!--EndFragment-->
</body>
</html>