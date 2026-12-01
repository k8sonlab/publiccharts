# publiccharts

[![Lint and Test Charts](https://github.com/k8sonlab/publiccharts/actions/workflows/lint-test.yaml/badge.svg)](https://github.com/k8sonlab/publiccharts/actions/workflows/lint-test.yaml)
[![Release Charts](https://github.com/k8sonlab/publiccharts/actions/workflows/cr.yaml/badge.svg)](https://github.com/k8sonlab/publiccharts/actions/workflows/cr.yaml)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)

A personal collection of Helm charts for self-hosted, home-lab and observability workloads.
Contributions are welcome!

## Available charts

| Chart | Description |
|-------|-------------|
| [github-exporter](charts/github-exporter) | Prometheus exporter for GitHub metrics |
| [librephotos](charts/librephotos) | LibrePhotos deployed as separate frontend, backend and proxy services |
| [mosquitto](charts/mosquitto) | Eclipse Mosquitto MQTT broker (MQTT 5, 3.1.1 and 3.1) |
| [netio-exporter](charts/netio-exporter) | Prometheus exporter for NETIO smart power sockets |
| [node-red](charts/node-red) | Node-RED, a web-based flow programming tool |
| [thanos](charts/thanos) | Thanos, highly available Prometheus with long-term storage |
| [unifi](charts/unifi) | UniFi Network Application |
| [zwave-js-ui](charts/zwave-js-ui) | Z-Wave JS UI, a Z-Wave control panel and MQTT gateway |

Each chart has its own `README.md` listing all configurable values.

## Installation

Charts are published both to a classic Helm repository and to an OCI registry (GHCR).

### Helm repository

```bash
helm repo add publiccharts https://k8sonlab.github.io/publiccharts
helm repo update
helm search repo publiccharts
helm install my-release publiccharts/<chart-name>
```

### OCI registry (GHCR) — recommended

```bash
helm install my-release oci://ghcr.io/k8sonlab/publiccharts/<chart-name> --version <chart-version>
```

To download a chart without installing it:

```bash
helm pull oci://ghcr.io/k8sonlab/publiccharts/<chart-name> --version <chart-version>
```

### Customizing values

```bash
# Inspect the defaults
helm show values publiccharts/<chart-name> > values.yaml

# Install with your overrides
helm install my-release publiccharts/<chart-name> -f values.yaml
```

## Contributing

1. Fork the repository and create a branch.
2. Make your changes under `charts/<chart-name>/` and bump `version` in `Chart.yaml`.
3. Update value documentation in `values.yaml`; chart READMEs are generated from
   `README.md.gotmpl` with [helm-docs](https://github.com/norwoodj/helm-docs):

   ```bash
   pre-commit install    # runs helm-docs automatically on commit
   # or run it manually
   helm-docs --chart-search-root=charts --skip-version-footer --sort-values-order=file
   ```

4. Lint and test locally:

   ```bash
   helm lint charts/<chart-name>
   ct lint --charts charts/<chart-name>
   helm unittest charts/<chart-name>   # for charts with a tests/ directory
   ```

5. Open a pull request. CI runs [chart-testing](https://github.com/helm/chart-testing) on changed charts.

Dependency updates are handled automatically by [Renovate](https://docs.renovatebot.com/).

## License

Licensed under the [Apache License 2.0](LICENSE). See [NOTICE](NOTICE) for details.