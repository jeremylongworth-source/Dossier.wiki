# Verification and pins

| Result | What it tells you |
|---|---|
| BagIt | Whether the external verifier validated the bag. |
| Profile | Whether the bag matches Dossier’s supported metadata and payload layout. |
| Pin | Whether the tag manifest matches the expected SHA-256 value, if supplied. |
| Requirements | Whether the checklist’s required entries are satisfied. |

**Inspect** reads the bag metadata and reports the checklist without running BagIt. Use **Verify** to check the actual bag and compare a pin. An intact bag can legitimately have missing evidence. A pin reported as unchecked should be recorded as unchecked in the handoff.

When the pin mismatches, confirm you received the intended copy and expected digest from the sender. When the verifier is unavailable, check that the configured script points to an accessible local file and that Python can run it.

[Back to the wiki home](Home)
