# Web Keep-Alive

Simple GitHub Actions scheduler that pings public health-check endpoints every ~13 minutes to keep free-tier web services awake.

## Adding a new service

Edit `.github/workflows/keep-alive.yml` and append the health check URL to the `URLS` array.
