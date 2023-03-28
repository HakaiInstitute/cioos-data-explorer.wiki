These are the requirements for getting an ERDDAP dataset into CEDA: 
 - ERDDAP version >= 1.80
 - Tabledap only, grids are not supported
 - Datasets must contain at least one of the supported [Ocean Variables](Ocean-Variables)

 - Datasets must have variables - `time`, `latitude`, `longitude`. If `depth` isn't available, the depth defaults to 0. Supported variable names for the depth variable are limited to `depth` and `altitude`
 - For datasets that have two lat/longs use a variable like `precise_lat`/`precise_lon`. See https://coastwatch.pfeg.noaa.gov/erddap/download/setupDatasetsXml.html#cdmTimeSeries
 - `cdm_data_type` must be one of `TimeSeries`, `TimeSeriesProfile`, `Profile`. Can't be a `Point`/`Trajectory`/`TrajectoryProfile`/`Other`
      - If you aren't sure which cdm_data_type to use, see:
           - https://coastwatch.pfeg.noaa.gov/erddap/download/setupDatasetsXml.html#EDDTableCdmTypes 
           - https://cfconventions.org/Data/cf-conventions/cf-conventions-1.9/cf-conventions.html#discrete-sampling-geometries
 - `platform` is strongly recommended in either [SeaVoX Platform Categories](http://vocab.nerc.ac.uk/collection/L06/current/) or [IOOS Platform Vocabulary](https://mmisw.org/ont/ioos/platform) formats. It will categorized based on groupings defined in the L06 vocabulary, for example, 'research vessel' will appear in CDE under 'surface vessel'. See [this example in ERDDAP](https://catalogue.hakai.org/erddap/info/HakaiQuadraWeather5min/index.html):
```
     platform: land/onshore structure
     platform_vocabulary: https://vocab.nerc.ac.uk/collection/L06/current/
```
 - `cde_ingest` is an optional dataset gobal to tell CDE not to harvest a dataset. Set `cde_ingest` to 'false' to disable harvesting.

 - Changes to your erddap dataset will take at least 24 hours to be reflected in the data explorer