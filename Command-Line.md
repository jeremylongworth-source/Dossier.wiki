# Command line

Set `EVIDENCEPACK_BAGIT_SCRIPT` to the full path of your local BagIt verifier before running this sample in a fresh checkout.

```powershell
$created = python -B evidencepack.py create examples/spec.json sample-bag --bagit-script $env:EVIDENCEPACK_BAGIT_SCRIPT | ConvertFrom-Json
python -B evidencepack.py inspect sample-bag
python -B evidencepack.py verify sample-bag --bagit-script $env:EVIDENCEPACK_BAGIT_SCRIPT --expected-tag-sha256 $created.tagmanifest_sha256
python -B evidencepack.py publish sample-bag review-copy --bagit-script $env:EVIDENCEPACK_BAGIT_SCRIPT --expected-tag-sha256 $created.tagmanifest_sha256
```

Use new names for `sample-bag` and `review-copy` on subsequent runs. For `verify`, exit `0` means integrity checks passed and requirements are complete. Exit `1` indicates passing integrity checks with an incomplete checklist, `2` indicates failed verification, and `3` indicates the verifier was unavailable or the operation could not complete.

[Back to the wiki home](Home)
