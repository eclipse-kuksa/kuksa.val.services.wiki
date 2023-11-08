Action  |      What              | COmment
--------|------------------------|------------
dev-container-build | Builds "integration container" | Adapted to KUKSA process
hvac-service  |Builds docker image for hvac, does not push | yes, but last published 8 months ago
lint | Does some linting | Yes, but ignores errors. if no-one checks, why not remove it?
mock_service | builds mock_service | yes
release | builds seat, hvac, mock | built 9 months ago, can be run on "latest"
release-prepare | Updates version in files as needed to given version and create pull request | Shall only be run manually