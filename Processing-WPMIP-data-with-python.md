#Processing WP-MIP Data with Python

The GRIB2 file format used to store forecasts in the WP-MIP archive has a long history in international exchanges; however, it is not a format that is easily manipulated with standard tools.  Fortunately, ECMWF supports the [earthkit](https://earthkit.ecmwf.int) package that -- among many other things -- provides easy access to GRIB2-formatted data within python.  Although discussions about potentially mirroring the WP-MIP archive with zarr files are underway, the ECCC-hosted GRIB2 files are currently the only way to access the project dataset.

## Installing Earthkit
Installing Earthkit in a python virtual environment will provide protection against changing python environments and system libraries.  Ensure that you have a reasonably up-to-date version of python installed on your system before proceeding (the current stable branch is 3.13; however, these commands work well with 3.12 as well).

Create a virtual environment with an updated installer
1. PATH_TO_VENV=/whatever/path/you/want
2. python -m venv ${PATH_TO_VENV}
3. source ${PATH_TO_VENV}/bin/activate
4. python -m pip install --upgrade pip

Install the earthkit package

5. pip install earthkit

## Reading WP-MIP forecasts
After downloading a sample data file through the WP-MIP Data Portal (accessible via the "Download Data" button on the [project website](https://www.wcrp-esmo.org/activities/wp-mip)), reading the data and displaying the metadata is accomplished using a simple python script.
```
import earthkit as ek
ds = ek.data.from_source('file', 'FILE_NAME.grib2').to_xarray()
ds
```
The data is now stored in a python xarray for processing, evaluation and diagnostics.  Note that other array-based formats can be used by replacing the `to_xarray()` with the method of choice.

