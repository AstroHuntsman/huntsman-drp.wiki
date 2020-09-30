### Python unit tests
The unit tests should be run in a docker container. To run the Python unit tests:
```
cd ${HUNTSMAN_DRP}/docker/testing
docker-compose up --abort-on-container-exit 
```
Before restarting the unit tests, please type:
```
docker-compose down
```
These tests will run in the cloud for pull requests to the `develop` branch.

### Coverage reports
Following successful tests, a codecov report is produced in the root directory. To view it, type:
```
open ${HUNTSMAN_POCS}/htmlcov/index.html
```