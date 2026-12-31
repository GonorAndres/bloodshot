# Vendored `pkg/ui` headers

These 11 files are an unmodified, byte-for-byte snapshot of the native headers
from `anomalyco/blood` `v0.0.28` (`c3b7430d145ebedb7248e0b92a86780d14c8c211`,
MIT license) under `pkg/ui/`.

They are vendored here so `bloodshot` can be fetched and compiled as a
standalone `blood pkg` dependency without reaching outside the package root into
a workspace `pkg/ui/` checkout. Do not edit them by hand; keep them in sync with
`scripts/BLOOD_SHA` (verified by `./scripts/bloodshot static` whenever `pkg/ui/`
is present).

Remove this directory once Blood exports C include directories from FFI
dependencies.
