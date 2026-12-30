# Installation and runtime prerequisites

## Current scope

The README describes Redpanda via Docker and its `rpk` Kafka-compatible client. Four patterns are documented, but this repository does not provide a pinned image or a verified local Compose deployment in the reviewed README.

## Install a local Redpanda broker

Use the official [Redpanda quickstart and installation documentation](https://docs.redpanda.com/) for the exact release and platform. Choose one image tag/digest and record it; do not use a moving `latest` tag for reproducibility. Run the broker only in an isolated disposable environment, bind client/admin listeners to loopback, and review advertised listener addresses before connecting clients.

Verify the selected distribution's client:

```bash
rpk version
rpk cluster info
```

The commands require a reachable broker and do not install or configure one. Do not connect cookbook experiments to fleet brokers or production topics.

## Validation

Use disposable topic names and synthetic events. Before claiming a working pipeline, verify topic creation, produce/consume round-trip, schema compatibility, retention behavior, and cleanup. Any topic deletion or broker-volume removal must be scoped to the disposable test environment.

**Status: upstream installation path documented; pinned deployment, broker runtime and pipeline patterns remain unverified.**
