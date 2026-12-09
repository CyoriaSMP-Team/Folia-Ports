# Dynamic maintenance scope audit

Audit date: 2026-12-09 (Asia/Bangkok)

This file records projects removed from active Folia-port maintenance because the official upstream now contains the relevant implementation. Repositories, branches, tags, releases, and source history are preserved. De-scoping means only that this team should stop maintaining a duplicate port.

## De-scoped: ProtocolLib

- Team repository: https://github.com/CyoriaSMP-Team/ProtocolLib-Folia
- Official upstream: https://github.com/dmulloy2/ProtocolLib
- Evidence:
  - Official release history records Folia initialization and subsequent Folia fixes in ProtocolLib 5.1.0: https://github.com/dmulloy2/ProtocolLib/releases
  - Official upstream plugin descriptor declares `folia-supported: true`: https://github.com/dmulloy2/ProtocolLib/blob/master/paper/src/main/resources/paper-plugin.yml
  - Official upstream default branch head observed during this audit: `f23b365fd1e62ef78c0d83085586f03bc8a81b9a`.
- Team fork head observed: `fa3dcf83447c2eb25cfecd0a862e4cb9b08d63de`.
- Comparison: team fork is 33 commits behind the inspected upstream head and adds only its CI workflow relative to the common base; no additional ProtocolLib implementation delta was identified in that comparison.
- Platform scope: official upstream carries the Paper/Bukkit implementation and explicit Folia support. Exact Minecraft/Java release matrix must be taken from the matching official release, not inferred from the descriptor.
- Decision: de-scoped from active Folia port work. Consume official ProtocolLib releases instead of maintaining a parallel Folia port.

## De-scoped: WorldGuard

- Team repository: https://github.com/CyoriaSMP-Team/WorldGuard-Folia
- Official upstream: https://github.com/EngineHub/WorldGuard
- Evidence:
  - Official `version/7.0.x` changelog records experimental Folia support in 7.0.16, then Folia fixes in 7.0.20 and 7.0.21: https://github.com/EngineHub/WorldGuard/blob/version/7.0.x/CHANGELOG.md
  - The official 7.0.21 changelog specifically records improved Folia detection and fixes for cross-world block interactions on Folia.
  - Official upstream branch head observed during this audit: `b1a75d0e73bd6fc16583247b96f6a7449a3df5ed`.
- Team fork head observed: `9f16dfe5806e47976d7a61aa42341fa619021e8b`.
- Comparison: the fork's inspected delta from the common base consists of maintenance workflows; no unique WorldGuard implementation changes were identified in that comparison.
- Platform scope: official upstream has Paper support and an explicitly documented Folia implementation. Changelog indicates ongoing fixes; do not infer all Minecraft/Java combinations from version numbers alone.
- Decision: de-scoped from active Folia port work and follow official WorldGuard releases. Preserve the team fork and its existing experimental releases unchanged.

## Audit limitations

- This is a source-level scope decision, not a claim that every feature has passed runtime functional testing on every Paper/Folia and Minecraft/Java combination.
- Existing team CI results are tied to their exact commit SHAs. They are not evidence for later upstream commits.
- Re-check official upstream release notes and plugin descriptors before consuming a new official release.
