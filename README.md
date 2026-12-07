# kyverno-helm-chart

This repository holds unmodified copies of the official [Kyverno](https://kyverno.io/) Helm chart.

| Chart | App version | Chart path | Package | SHA-256 | Source |
| --- | --- | --- | --- | --- | --- |
| 3.10.0 | v1.20.0 | `charts/kyverno-3.10.0/` | `packages/kyverno-3.10.0.tgz` | `55961392dc0821eb367323f0e9585c061dd4407ef7ada921bd56ea1642c2a301` | [Artifact Hub](https://artifacthub.io/packages/helm/kyverno/kyverno/3.10.0) / [kyverno-3.10.0.tgz](https://kyverno.github.io/kyverno/kyverno-3.10.0.tgz) |
| 3.6.4 | v1.16.4 | `charts/kyverno/` | `packages/kyverno-3.6.4.tgz` | `267c89da027c98852f30338822ff1d329f9227e494128d4988d3c91d42116569` | [Artifact Hub](https://artifacthub.io/packages/helm/kyverno/kyverno/3.6.4) / [kyverno-3.6.4.tgz](https://kyverno.github.io/kyverno/kyverno-3.6.4.tgz) |

The SHA-256 values match the digests published on Artifact Hub and in the official Helm repository `index.yaml` at https://kyverno.github.io/kyverno/.

Chart files were extracted from the official packages without changes. The original `.tgz` files are kept under `packages/`. The existing `charts/kyverno/` tree is the 3.6.4 chart and was left in place.

[Kyverno's release support policy](https://kyverno.io/docs/releases/) currently lists **v1.20** (chart 3.10.0) as the supported community release, tested with Kubernetes v1.34–v1.37. Chart 3.6.4 (app version v1.16) is outside that community patch window.

## License

The upstream project and charts are licensed under the Apache License, Version 2.0. Copyright The Kyverno Authors.

The top-level `LICENSE` file is the Apache-2.0 text from the [kyverno/kyverno](https://github.com/kyverno/kyverno) GitHub repository. The text at tags `v1.16.4` and `v1.20.0` is identical.
