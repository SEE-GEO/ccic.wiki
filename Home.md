# FAQs

* When I open a zarr file I get `ValueError: codec not available: 'log_bins'`.

  This is likely a consequence of not registering the `LogBins` codec from `ccic/codecs.py`. The easiest solution is to import `ccic`, even if no function is explicitly used. For example,

  ```python
  import ccic
  import xarray as xr
  ds = xr.open_zarr('ccic_gridsat_201501010000.zarr')
  ```

* What is the meaning of the variable `inpainted`?

  The input data can present missing data. When processing the data, the argument `--inpainting` can be used to indicate if the retrieval had a missing input for each pixel. See [#31](https://github.com/SEE-GEO/ccic/issues/31) for further details.

* Processing (executing retrievals) becomes idle after a while.

  This can happen when the maximum available memory in the system is reached. The operating system can kill child processes without issuing any message. See [#30](https://github.com/SEE-GEO/ccic/issues/30#issuecomment-1470318120) for more details.

* The `process` command generates a database. The CPCIR data has two timestamps per file. To which timestamps do the statistics `tiwp_min`, `tiwp_max`, `tiwp_mean`, and `n_missing` refer to?

  These statistics are computed using both timestamps, as the filename is the unit of computation.

# Processing CCIC in the cluster

These are notes to reproduce the processing of CCIC data in the Alvis cluster. An (edited) version of the Slurm bash script used to submit the job can be found [in this gist](https://gist.github.com/adriaat/99a5955572f3c47dd501460711be438a).

* The complete processing of all CPCIR data took nearly two months.
* There were usually 4 simultaneous jobs, i.e. 4 nodes being used. In particular, A100's nodes were used, if available.
* During two weeks, 8 simultaneous jobs were executed.
* There were two main issues when processing CPCIR data:
  1. A problem when downloading or accessing the downloaded CPCIR data. The download could fail (e.g. the CPCIR server failing to deliver) or the downloaded file could be corrupted. See [#65](https://github.com/SEE-GEO/ccic/issues/65) and [#84](https://github.com/SEE-GEO/ccic/issues/84). This required new passes.
      - To avoid potential issues with the CPCIR server, the processing database was first populated (manually, with a local change to the ccic code), and then processing was run always with the `--failed` argument.
  2. A leak of some kind or misuse of software, with jobs not terminating until the time limit is reached, even if the code is done executed. See [#67](https://github.com/SEE-GEO/ccic/issues/67).
* The GPU was inefficiently used. At the time of writing, `ccic` uses a lock when processing the tiles which locks the GPU usage. This lock was deactivate locally and 3 processes (`--n_processes 3`) were used to run inference, maximizing the GPU usage. See [this comment](https://github.com/SEE-GEO/ccic/issues/67#issuecomment-1883218373).
* The database got corrupted at some point, yielding the error message `DatabaseError: database disk image is malformed`. See [#76](https://github.com/SEE-GEO/ccic/issues/76) on details about how it was fixed.