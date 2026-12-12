# recount 1.41.2

SIGNIFICANT USER-VISIBLE CHANGES

* `recount` now uses `cli` and `rlang` for its error, warning, and other
messages, following the tidyverse style, as done in `biocthis` for
<https://github.com/lcolladotor/biocthis/issues/47>. `download_retry()`
now shows the download error as the cause of its own error.

