These are the requirements for getting a dataset into CEDA: 
 - ERDDAP version >= 1.80
 - Tabledap only, grids are not supported
 - Datasets must contain at least one supported [Essential Ocean Variables](Essential Ocean Variables (EOVs))
 - Datasets must have variables - `time`, `latitude`, `longitude`. If `depth` isn't available, the depth defaults to 0
 - For datasets that have two lat/longs use `preciseLat`/`preciseLon`. See https://coastwatch.pfeg.noaa.gov/erddap/download/setupDatasetsXml.html#cdmTimeSeries
 - `cdm_data_type` must be one of `TimeSeries`, `TimeSeriesProfile`, `Profile`, `Point`. Can't be a `Trajectory`/`TrajectoryProfile`/`Other`
      - If you aren't sure which cdm_data_type to use, see:
           - https://coastwatch.pfeg.noaa.gov/erddap/download/setupDatasetsXml.html#EDDTableCdmTypes 
           - https://cfconventions.org/Data/cf-conventions/cf-conventions-1.9/cf-conventions.html#discrete-sampling-geometries

<s> - a CKAN record, which provides things like title, organization, and eovs</s>
