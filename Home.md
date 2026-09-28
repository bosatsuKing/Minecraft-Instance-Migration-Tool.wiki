<html><body>
<!--StartFragment--><html><head></head><body><h1><span>Minecraft Instance Migration Tool</span></h1><p><span>Minecraft の MOD パックや起動構成を変更するときに、</span><br><span>旧インスタンスから新インスタンスへユーザーデータを</span><strong><span>選択的かつ安全に移行するための Windows デスクトップツール</span></strong><span>です。</span></p><blockquote><p><span>[!IMPORTANT]</span><br><span>現在は </span><strong><span>v1.0 リリース前</span></strong><span>です。</span><br><span>Phase 4.6 までの migration 機能実装・互換性整理は完了しており、現在は </span><strong><span>Phase 5.0 — Release Hardening</span></strong><span> に進んでいます。</span></p></blockquote><div><hr></div><h2><span>What this tool does</span></h2><p><span>Minecraft インスタンス間で、次のデータを選択して移行できます。</span></p>
対象 | Recommended
-- | --
options.txt | ✅
config | ✅
resourcepacks | ✅
shaderpacks | ✅
schematics | ✅
XaeroWaypoints | ✅
XaeroWorldMap | ✅
itemscroller | ✅
g4mespeed | ✅
saves | 任意
screenshots | 任意

<p><span>Phase 4.6 時点の検証baseline:</span></p><ul><li><p><span>429 automated tests passed</span></p></li><li><p><span>6 FlaUI UI smoke tests passed</span></p></li><li><p><span>Build warnings: 0</span></p></li><li><p><span>Build errors: 0</span></p></li><li><p><span>Hosted </span><code><span>verify</span></code><span>: success</span></p></li><li><p><span>Hosted </span><code><span>ui-smoke</span></code><span>: success</span></p></li></ul><div><hr></div><h2><span>Wiki navigation</span></h2><h3><span>For users</span></h3><ul><li><p><span>[[Getting Started]]</span></p></li><li><p><span>[[Installation]]</span></p></li><li><p><span>[[Migration Guide]]</span></p></li><li><p><span>[[Migration Rules]]</span></p></li><li><p><span>[[Backup and Recovery]]</span></p></li><li><p><span>[[Capacity Preflight]]</span></p></li><li><p><span>[[Troubleshooting]]</span></p></li><li><p><span>[[FAQ]]</span></p></li></ul><h3><span>About the project</span></h3><ul><li><p><span>[[ModPackTransfer Compatibility]]</span></p></li><li><p><span>[[Safety Model]]</span></p></li><li><p><span>[[Release and Versioning]]</span></p></li></ul><h3><span>For developers</span></h3><ul><li><p><span>[[Architecture]]</span></p></li><li><p><span>[[Testing]]</span></p></li><li><p><span>[[Development Guide]]</span></p></li></ul><div><hr></div><h2><span>Safety philosophy</span></h2><p><span>このツールでは、ユーザーデータを扱う filesystem operation を安全側に倒すことを優先しています。</span></p><p><span>不明な状態を成功とはみなしません。</span></p><pre><code><span>Inspect
  ↓
Plan
  ↓
Preview
  ↓
Capacity Preflight
  ↓
Backup
  ↓
Live Revalidation
  ↓
Execute
  ↓
Independent Verification
  ↓
Completed / RecoveryRequired</span></code></pre><p><span>判断できない状態、変更を検知した状態、検証できない状態では処理を止めます。</span></p><div><hr></div><h2><span>Important limitations</span></h2><p><span>現在、以下は保証していません。</span></p><ul><li><p><span>Minecraft / MOD / Loader 間の互換性判定</span></p></li><li><p><span>Merge conflict</span></p></li><li><p><span>automatic rollback resume</span></p></li><li><p><span>exact NTFS metadata clone</span></p></li><li><p><span>automatic update</span></p></li></ul><p><strong><span>データを安全にコピーできることと、そのデータが新しい Minecraft 環境で互換性を持つことは別です。</span></strong></p><div><hr></div><h2><span>Release status</span></h2><p><span>現在は正式な </span><code><span>v1.0.0</span></code><span> を公開していません。</span></p><p><span>Phase 5.0 では以下の Release Hardening を予定しています。</span></p><ul><li><p><span>Windows x64</span></p></li><li><p><span>.NET 10 self-contained</span></p></li><li><p><span>portable ZIP</span></p></li><li><p><span>Windows installer</span></p></li><li><p><span>SHA-256 checksums</span></p></li><li><p><span>signing pipeline</span></p></li><li><p><span>GitHub Actions release workflow</span></p></li></ul><p><span>その後 Phase 5.1 で clean-machine validation を実施し、Stable Release の出荷判定を行います。</span></p><div><hr></div><p><span>Minecraft Instance Migration Tool is an independent community project and is not an official Minecraft, Mojang, or Microsoft product.</span></p></body></html><!--EndFragment-->
</body>
</html>