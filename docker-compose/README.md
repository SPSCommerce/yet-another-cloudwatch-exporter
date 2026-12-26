## Setting up a local docker-compose environment

This folder contains a [docker-compose](./docker-compose.yaml) configuration file to start a local development environment. 
This includes:
- YACE, using as config file [yace-config.yaml](./yace-config.yaml)
- Prometheus, with a scraping configuration targeting YACE
- Grafana, with authentication enabled and the Prometheus datasource configured

Create a dedicated AWS shared credentials file containing only the profile needed for this demo,
with permissions allowing the exporter container user (UID 1000) to read it. Set `AWS_CREDENTIALS_FILE` to its absolute path;
only that file is mounted read-only into YACE, not your entire `~/.aws` directory.
Set `AWS_REGION` and `AWS_PROFILE` to the region and profile in that file.

```bash
# Set the dedicated credentials file, region and profile for this session
export AWS_CREDENTIALS_FILE=/absolute/path/to/demo-credentials
export AWS_REGION=us-east-1 AWS_PROFILE=sandbox

# Build and start the demo
docker-compose build
docker-compose up -d
```

Grafana requires a login. Both web UIs are published only on the local host.
After that, Prometheus will be exposed at [http://localhost:9090](http://localhost:9090), and Grafana in [http://localhost:3000](http://localhost:3000).
