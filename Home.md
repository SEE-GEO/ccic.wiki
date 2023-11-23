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