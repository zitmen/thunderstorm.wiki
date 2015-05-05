  * [Approximate localization of molecules](#approximate-localization-of-molecules)
  * [Data analysis](#data-analysis)
  * [Table with localization results](#table-with-localization-results)
  * [Post-processing](#post-processing)
  * [Visualization](#visualization)
  * [Import/Export](#import-export)
  * [Update](#update)
  * [Report a bug](#report-a-bug)

## Approximate localization of molecules
  * _What is_ "`Peak intensity threshold`" _and what are the units?_<br>This can be a number or a mathematical expression, see the [threshold documentation](Specifying-a-threshold-for-approximate-detection-of-molecules). The units are A/D counts but note that the **threshold is applied to the filtered image!** Use the preview button in `Run Analysis → Preview` to see the filtered image and its values.


## Data analysis
  * _Message_ "`Camera base level is set higher than values in the image!`" _during the data analysis._<br>This is just a warning that the camera base level (digitizer offset) is set too high. For such a frame, a minimum intensity value of the current image is subtracted from the image instead of using the value specified in the [camera setup](Guidelines-for-the-choice-of-parameters#camera). Data are processed but the estimated photon count will be probably wrong. Please, set the camera base level according to the specification sheet supplied by the camera manufacturer.


## Table with localization results
  * _Histogram of variables seems to be empty._<br>Automatic binning uses minimum and maximum value of the variable. This might not work if there are outliers. Try to use manual binning instead.


## Post-processing
  * _How to display/export only molecules around a specified center?_<br>Use a [filter rule](Post-processing-modules#filter) with definition of a disc, e.g., `(x-10000)^2 + (y-10000)^2 < 2000^2`.


## Visualization
  * _Regular grid artefacts in the image?_<br>These are false positive detections. To remove them, use higher threshold value for approximate localization of molecules and process the data again, or use a [filter post-processing](Post-processing-modules#filter) to remove molecules with small sigma and high intensity.
  * _Image coordinates shown in ImageJ vs. `x` and `y` columns shown in the table with localization results._<br>These coordinates match only if `Left top x = 0` and `Left top y = 0` in the Visualization ROI setup. 
  * _What is visualized?_<br>This depends on what post-processing steps were applied. Visualized are values in the current table with localization results.


## Import/Export
  * _CSV_<br>This is a text file with comma separated values. For import/export with, e.g., MS Excel, please make sure that the system localization settings use a point to separate decimal numbers (not comma as it is in some countries) and that comma is used to separate numbers.
  * _XLS_<br>This is a text file with values separated by a tabulator and not a MS Excel spread sheet.
  * _What is exported?_<br>This depends on what post-processing steps were applied. Exported are values in the current table with localization results.
  * _Message_ "`X and Y columns not found in Results table....`" _during the results import._<br>Colum names are case sensitive. Make sure that columns `x` and `y` (small letters) are present in the file header.


## Update
  * Due to recent changes on Google Drive, previous versions of ThunderSTORM (<1.3) cannot be updated automatically using the build-in updater. This has been fixed but you need to install the [latest stable version](https://googledrive.com/host/0BzOGc-xMFyDYR1JaelZYQmJsaUE/builds/stable/latest.html) manually.


## Report a bug
  * See [Installation instructions](Installation#report-a-bug)
