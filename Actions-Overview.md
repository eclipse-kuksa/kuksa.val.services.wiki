Action  |      What              | Functional?
--------|------------------------|------------
dev-container-build | Builds "integration container" | Last run 8 months ago, fails!
dev-container-build-prerelease | Builds "integration container" with "prerelease" label | Last run 8 months ago, fails!

hvac-service  |Builds docker image for hvac, does not push | yes, but last published 8 months ago
lint | Does some linting | Yes, but ignores errors. if no-one checks, why not remove it?
mock_service | builds mock_service | yes
release | builds seat, hvac, mock | built 9 months ago, can be run on "latest"