## New Submission (Wave 3 — Submit After `dicomtk` >= 0.7.0 and `dicomtk.ai` Are on CRAN)

This is a new submission of `dicomtk.server` `1.0.0`, the multi-user research
server and honest-broker custody satellite package for `dicomtk`.

* Note on dependencies: `dicomtk.server` imports `dicomtk (>= 0.7.0)` and
  suggests `dicomtk.ai (>= 0.1.0)`. Submit after Wave 1 (`dicomtk` `0.7.0`) and
  Wave 2 (`dicomtk.ai` `0.2.0`) are published on CRAN.
* Note on `server_create_context()` example: wrapped in `\donttest{}` because
  `dicomtk::dicom_key_provider()` intentionally runs Argon2id key derivation
  (~4.6s CPU).

## R CMD check results

0 errors | 0 warnings | 1 note (New submission)

## Test environments

* Local Windows 11 x64, R 4.5.2 (ucrt), Rtools45

## Downstream dependencies

There are no reverse dependencies on CRAN.
