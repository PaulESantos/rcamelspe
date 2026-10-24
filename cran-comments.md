## Resubmission

This is a resubmission addressing comments from Leonore Hochhauser:

* **Example wrapping**: Replaced `\dontrun{}` with `\donttest{}` in `download_pe_data()` and `download_camels_pe()` examples for functions that download data.
* **No default write paths**: Removed default path in `download_pe_data()`, making `dest_dir` an explicit required argument so functions never write by default to the user's home filespace. All examples and tests write exclusively to `tempdir()`.
* **Reset options() and parameters**: Guaranteed that user options and CPU settings are reset on exit via `on.exit()` and restored at script termination in `inst/benchmarks/run-benchmark.R`. Added explicit options reset in `set_camels_pe_path()` examples, vignettes, and tests.

## Test environments
* local Windows 11 x64, R 4.6.1
* win-builder (devel and release)

## R CMD check results
Status: 1 NOTE (expected for new submissions)

0 errors | 0 warnings | 1 note

* checking CRAN incoming feasibility ... NOTE
  New submission - first submission to CRAN.

