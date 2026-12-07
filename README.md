# kyverno-helm-chart

This repository holds unmodified copies of the official [Kyverno](https://kyverno.io/) Helm chart.

| Chart | App version | Chart path | Package | SHA-256 | Source |
| --- | --- | --- | --- | --- | --- |
| 3.10.0 | v1.20.0 | `charts/kyverno-3.10.0/` | `packages/kyverno-3.10.0.tgz` | `55961392dc0821eb367323f0e9585c061dd4407ef7ada921bd56ea1642c2a301` | [Artifact Hub](https://artifacthub.io/packages/helm/kyverno/kyverno/3.10.0) / [kyverno-3.10.0.tgz](https://kyverno.github.io/kyverno/kyverno-3.10.0.tgz) |
| 3.6.4 | v1.16.4 | `charts/kyverno/` | `packages/kyverno-3.6.4.tgz` | `267c89da027c98852f30338822ff1d329f9227e494128d4988d3c91d42116569` | [Artifact Hub](https://artifacthub.io/packages/helm/kyverno/kyverno/3.6.4) / [kyverno-3.6.4.tgz](https://kyverno.github.io/kyverno/kyverno-3.6.4.tgz) |

The SHA-256 values match the digests published on Artifact Hub and in the official Helm repository `index.yaml` at https://kyverno.github.io/kyverno/.

Chart files were extracted from the official packages without changes. The original `.tgz` files are kept under `packages/`. The existing `charts/kyverno/` tree is the 3.6.4 chart and was left in place.

[Kyverno's release support policy](https://kyverno.io/docs/releases/) currently lists **v1.20** (chart 3.10.0) as the supported community release, tested with Kubernetes v1.34–v1.37. Chart 3.6.4 (app version v1.16) is outside that community patch window.

## Container images

Every container image referenced by these chart copies is listed below. Digests were resolved with [crane](https://github.com/google/go-containerregistry) 0.22.1 on **2026-12-07 14:57–14:58 Asia/Taipei (UTC+8)**. The charts do not pin image digests. Tags can be re-pushed, so these SHAs are point-in-time.

Machine-readable copies of the same inventory are in [`images/inventory.csv`](images/inventory.csv) and [`images/inventory.json`](images/inventory.json).

### Chart 3.6.4 (appVersion v1.16.4)

| component | image:tag | index digest | amd64 digest | arm64 digest | default/optional |
| --- | --- | --- | --- | --- | --- |
| admission-controller init (kyvernopre) | `reg.kyverno.io/kyverno/kyvernopre:v1.16.4` | `sha256:e42573b727baba15ad5b910f154876cce9349b96b9ce967c821bd21c9ddd01b1` | `sha256:720bfaec055573d7e7ba0684ce4e912d7edfb856f7e15cff30a10818850bc7e6` | `sha256:5d6edc9defcd26fb465da4910c080360eb0a719f25a90d8a0f80aafdd3fdeec3` | default |
| admission-controller | `reg.kyverno.io/kyverno/kyverno:v1.16.4` | `sha256:36d00cadc94d75103ea06b55608ca12a3cea957382cb90232ad54404f31edc41` | `sha256:4ec48acd28126b28c00010cf5765c112bf52c46e00d3097f8fa926581665221d` | `sha256:cc63eea72fb968ab5979555ea3270ec05bdfa69f797918de9f595103859419eb` | default |
| background-controller | `reg.kyverno.io/kyverno/background-controller:v1.16.4` | `sha256:2260e6533d8cfbc27f71def2cc68b1faa0351be7ce6717c79b80923443f1a827` | `sha256:90db849093c0cf5f181a19034d8ecd773659b64815935f9f28d8028e07070ce1` | `sha256:f4e166f5304b515885fcba43a81be59f00c369bf36135dc93aae22891921d535` | default |
| cleanup-controller | `reg.kyverno.io/kyverno/cleanup-controller:v1.16.4` | `sha256:c997946c89d36654d83cb058e0de171207adea982c452e60bcbdddc21128cb0c` | `sha256:679363d51691aa5178f12cdc6bc0713b3b4ad86c413960e3cd0eab0a347e9829` | `sha256:5ca21d2cdd99d51a3acf7148346646244c83c4accfceb5001fc83d84aa4813ce` | default |
| reports-controller | `reg.kyverno.io/kyverno/reports-controller:v1.16.4` | `sha256:f5a0485208a9815ce0d75adf525bba748460e9afe62348bb28f447f44e0f0848` | `sha256:2b5d49cb91614ad18df81d806268ad995a1a1a74b23243df5315b82dd3ed1c4e` | `sha256:a7dbee873ed2b5b412c324030eb2e7dab3b1d5eb572d504d564f71226d882430` | default |
| CRD migration hook (post-upgrade Job kyverno-migrate-resources) | `reg.kyverno.io/kyverno/kyverno-cli:v1.16.4` | `sha256:9a739dab480dd92c123d1271ff50f7b5ec0ce0d6e510161e86566c61b5852edd` | `sha256:3e5425b4b404df6ea009d88f8b8c35018550062b761cb439fa6b8f5c89ac61c0` | `sha256:0bf41a51b3961932420dc9ecc29a6ab388c1576b4c88faad666c519dc418417f` | default (helm hook) |
| webhooksCleanup pre-delete hooks (Jobs kyverno-rm-mutatingwhconfig, kyverno-rm-validatingwhconfig, kyverno-scale-to-zero) | `registry.k8s.io/kubectl:v1.32.7` | `sha256:3c526815897478b22becbb5d2eadf0e0c021b41248400b8bcc8c6f32132442d2` | `sha256:98f8740b5dd6650541a09bf7bd04389471824617d4cb031a7d8c553beb796276` | `sha256:817c00478b22e02a1c9b34cdb0a8bf220f92c947184d8601d455be5377992f34` | default (helm hook) |
| helm test pods | `docker.io/curlimages/curl:8.10.1` | `sha256:d9b4541e214bcd85196d6e92e2753ac6d0ea699f0af5741f8c6cccbfcf00ef4b` | `sha256:fcff5cf7a4b895da7bd2933c914938db2b05d2113fa0d6c55b6d29930408f661` | `sha256:9104e79d80a4c118beb7ecebe87dd1107453bd1df7b1e26bad66ab36845bf9f8` | default (helm test) |

Enabling grafana, openreports CRDs, or `webhooksCleanup.autoDeleteWebhooks` does not add any further images. There is no policy-reporter subchart and no Kyverno cleanup CronJob.

### Chart 3.10.0 (appVersion v1.20.0)

| component | image:tag | index digest | amd64 digest | arm64 digest | default/optional |
| --- | --- | --- | --- | --- | --- |
| admission-controller init (kyvernopre) | `reg.kyverno.io/kyverno/kyvernopre:v1.20.0` | `sha256:339067e083430e0c97007541bef9cfdbac89bee13f7228772c77ae8aead14b8b` | `sha256:0b3ef40d1570c36b5f00c2847e48c1be80130af2eb97712f78f6fb225a064625` | `sha256:ef802fc58229911c73b49de31148b7559c03e4c0098b9d7ef4f9ca44be51f34f` | default |
| admission-controller | `reg.kyverno.io/kyverno/kyverno:v1.20.0` | `sha256:9de49c5416ea536f00a205527197ac048abdf32c5a75d633cd9afff8928f359d` | `sha256:60c02e59bc914bee8eea21534720fff45fc8c81a3ceff09bdc84c3ab53fa4e90` | `sha256:e28b751644b544e72a7633d7578220c2a2f2333bef6365491c0dfd369d46d703` | default |
| background-controller | `reg.kyverno.io/kyverno/background-controller:v1.20.0` | `sha256:c72df38320a48fc9de10f9d23d087a117853bb08207b7f60f6d1e8457fb3ddb7` | `sha256:a487519fe607c3ff01f7e1d1493d7c7bc84cb4118a2b5edc24611b1a507cb6f3` | `sha256:45287fe4ab60fd4e9e0f9f052fd89baa758f484bfb9d550e9c976147484c3bde` | default |
| cleanup-controller | `reg.kyverno.io/kyverno/cleanup-controller:v1.20.0` | `sha256:0f9ce0c203561c52499e871a987ff987371f57385fcafe7af1a01dfd6db1feee` | `sha256:2c3356d8aa2d2b3001c804a5168d0d6604201b03694dd5bceb0e2db7a3520dcf` | `sha256:9b3026f5c6393742c3c9364d1f92f3b8655f4585566ebbcf2e3ec63beec64f3a` | default |
| reports-controller | `reg.kyverno.io/kyverno/reports-controller:v1.20.0` | `sha256:f54e3cc106fadb1a615d0ec11c42f741f51d3580a5f70dfbe7bd7ec58864ef03` | `sha256:a9b9bec641d46ef51d010769aac2bf4b6a2df1ff073bc8004a4ae970d6ebaf1b` | `sha256:f663d8aa6f0c354727fea63984cfee6804146ce0017353b2ae6ddbd5508b7a05` | default |
| CRD migration hook (post-upgrade Job kyverno-migrate-resources) and legacy policy check hook (pre-install,pre-upgrade Job kyverno-check-legacy-policies) | `reg.kyverno.io/kyverno/kyverno-cli:v1.20.0` | `sha256:bd2b8b7c9d550ecf04e0bacaf351adce2f82ce67fd3f291075edcee7f8ab4ab4` | `sha256:bad7a1e87521f29a76a2ab20587af8ca1d8a0cf0e478ff73db1e994e52c81ed3` | `sha256:f701d3a5b268a670f7d17f2d3fa1dd339bdebed44d8d580da463dda10fd1b1b9` | default (helm hook) |
| webhooksCleanup pre-delete hooks (Jobs kyverno-rm-webhooks, kyverno-scale-to-zero) and helm test pods | `ghcr.io/kyverno/readiness-checker:v1.20.0` | `sha256:6079a30d75fe7ba868a5a7e5dfa71ee92a3a8bae97adcea1c8cfb1009280ee6c` | `sha256:db5b8331335ff4b799daf3b6f112a744ed2891a1ef8507ee4e42669a8b576e18` | `sha256:d9d32035e1f1f2f6aef60b697acbafd5856df59c2f79fa7acfdb8519408aee19` | default (helm hook and helm test) |
| reports-server (optional subchart) wait-for-reports-server init on admission/background/cleanup/reports controllers | `ghcr.io/kyverno/readiness-checker:v1.20.0` | `sha256:6079a30d75fe7ba868a5a7e5dfa71ee92a3a8bae97adcea1c8cfb1009280ee6c` | `sha256:db5b8331335ff4b799daf3b6f112a744ed2891a1ef8507ee4e42669a8b576e18` | `sha256:d9d32035e1f1f2f6aef60b697acbafd5856df59c2f79fa7acfdb8519408aee19` | optional |
| reports-server Deployment | `ghcr.io/kyverno/reports-server:v0.1.7` | `sha256:38aeea06de3d5de255fb07c0dd40fc70d0d816982dfcc93d7dafb5432060ab02` | `sha256:4c669758880f9816577c7fa500fa271c73565f21590a620df2356c4cef1fb7b6` | `sha256:1e4261dea9d1aeb42254359927239803db74b130ae84340d26e42419dc1adffa` | optional |
| reports-server bundled PostgreSQL (and pg_dumpall backup CronJob when backup.enabled) | `docker.io/bitnamilegacy/postgresql:16.1.0-debian-11-r22` | `sha256:2c2dddcaee2ffa5147acbc415c3107403c3753913d2b355963ad4e1c9130bd89` | `sha256:b4dcc0be08b6369d6583407346e91c94f5922373744cc4542947ce9216c84dc2` | `sha256:a0e764e37b9b91313df9be21d3e8cd44237e4f30ed31fec0dd0fa9520d674c5d` | optional |
| reports-server PostgreSQL volumePermissions init (init-chmod-data) | `docker.io/bitnami/os-shell:11-debian-11-r95` | unresolved (`MANIFEST_UNKNOWN`) | — | — | optional |
| reports-server PostgreSQL metrics sidecar | `docker.io/bitnami/postgres-exporter:0.15.0-debian-11-r6` | unresolved (`MANIFEST_UNKNOWN`) | — | — | optional |
| reports-server etcd StatefulSet (alternative backend) | `quay.io/coreos/etcd:v3.5.15` | `sha256:0934690612905554eb61ddefb9faaaecb47c2f6931dbb453e694358092ee8990` | `sha256:63ca0fa512664b8351bfa6175e88bea0beeff9857326f973227d47a3181ae602` | `sha256:b234b876dcaf0f39a7d566180c04194886b63f581ef82d0890fe2f7da990891f` | optional |
| reports-server APIService pre-delete cleanup hook (Job kyverno-reports-server-pre-delete-api-services-cleanup) | `registry.k8s.io/kubectl:v1.34.1` | `sha256:59bafa07ff3a6d4b417e7633ddb9d79a9606ca98bf64bac080b3e65748669250` | `sha256:1c4b5d27637ee81e189e792a6e94371f4aa3ad12ac0d6d0e69216e7f420f6692` | `sha256:8c374f2041d31c2af0771dae99174690f530b31d85a05f00c7fbd4598a4b8fef` | optional |

`docker.io/bitnami/os-shell:11-debian-11-r95` and `docker.io/bitnami/postgres-exporter:0.15.0-debian-11-r6` are **unresolved**: Docker Hub returned `MANIFEST_UNKNOWN` for those `docker.io/bitnami/*` tags (the repositories the chart still references). The same tags exist on `docker.io/bitnamilegacy/os-shell` and `docker.io/bitnamilegacy/postgres-exporter` (index digests `sha256:d44e4df92f846e7cfbac27c9454c5f5966dfbb8dff8e56a682f24e815dc65626` and `sha256:103ca8e0aa9fae8163a4e6c79d4a9dbe9a48fae414a14aeae3fd8cc539050058`), but those are different repositories and are noted here only as a possible relocation — the same move reports-server already applied for PostgreSQL (`docker.io/bitnamilegacy/postgresql`).

### Differences between 3.6.4 and 3.10.0

- The five official Kyverno runtime images plus `kyverno-cli` move from tag `v1.16.4` to `v1.20.0` (new digests).
- Helm tests change from `docker.io/curlimages/curl:8.10.1` to `ghcr.io/kyverno/readiness-checker:v1.20.0`.
- Webhook pre-delete hooks change from `registry.k8s.io/kubectl:v1.32.7` to the same `readiness-checker:v1.20.0`.
- 3.10.0 adds a default pre-install/pre-upgrade legacy-policy-check hook, also using `kyverno-cli:v1.20.0`.
- 3.10.0 adds the optional reports-server stack (reports-server, bitnamilegacy PostgreSQL, optional etcd, optional Bitnami os-shell/exporter, kubectl v1.34.1). None of that exists in 3.6.4.
- A default 3.10.0 install no longer uses kubectl. kubectl only appears if reports-server is enabled, and then at `v1.34.1` rather than `v1.32.7`.

## License

The upstream project and charts are licensed under the Apache License, Version 2.0. Copyright The Kyverno Authors.

The top-level `LICENSE` file is the Apache-2.0 text from the [kyverno/kyverno](https://github.com/kyverno/kyverno) GitHub repository. The text at tags `v1.16.4` and `v1.20.0` is identical.
