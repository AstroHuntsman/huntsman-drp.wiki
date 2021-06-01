Welcome to the huntsman-drp wiki!

`huntsman-drp` is designed to be an automated data reduction pipeline for the Huntsman telescope. The DRP uses a `mongoDB` database to store all metadata for both raw and calibrated files. This database should not be accessed directly, but through the `huntsman-drp` API. 

There are several docker services associated with the DRP, which perform the following tasks automatically:

- Ingestion: The processes of adding metadata from new raw FITS images into the `mongoDB` database. 

- Master calib creation: The process of creating master calibration frames (biases, darks and flats) when new raw calibs become available.

- Data quality monitoring: The gathering and storing of data quality metrics from calibrated images, like the PSF FWHM and magnitude zero point.

### Starting docker services
Most of the time, the docker services should already be running. If they are not, run:
```
cd huntsman-config/conf_files/drp
git pull
docker-compose pull
docker-compose --env-file dccompute3.env up
```

### Using the DRP
Once the docker services are running, use the following command to enter an interactive control session:
```
docker exec -it hunts-drp-control /bin/bash
```

### Testing

If you want to test local changes to either `huntsman-drp` or `obs_huntsman`, set the following environment variables:
- `HUNTSMAN_DRP` should point to the local `huntsman-drp` repository.
- `OBS_HUNTSMAN` should point to the local `obs_huntsman` repository.

Then run:
```
bash ${HUNTSMAN_DRP}/scripts/testing/run-local-tests.sh
```
