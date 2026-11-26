<!--
SPDX-FileCopyrightText: NOI Techpark <digital@noi.bz.it>

SPDX-License-Identifier: CC0-1.0
-->

# Helmfile

`deploy/helmfile.yaml.gotmpl` brings up the platform layer of a cluster (ingress,
cert-manager, databases, message brokers, core services, monitoring) in one command. It
replaces the step-by-step instructions in [helm.md](helm.md) for the Scaleway clusters.

Secrets live encrypted in `deploy/secrets/<env>.yaml` ([sops](https://github.com/getsops/sops)
with an [age](https://github.com/FiloSottile/age) key) and are rendered into the cluster by the
`cluster-secrets` release. Nothing secret is created by hand anymore.

## Layout

```
deploy/                       what runs where
  helmfile.yaml.gotmpl
  environments/<env>.yaml     non-secret per-environment settings
  secrets/<env>.yaml          sops-encrypted; init.sh creates and extends them
  values/<release>/
    values.yaml               every environment
    <env>.yaml                per environment (image tags, hostnames)
  aws/                        everything only the manual AWS setup in helm.md uses:
    values/<release>/         AWS-only releases, and aws.yaml / aws-<env>.yaml overlays
    manifests/                storage classes, Route53 issuers, pomerium kustomization
infrastructure/helm/          charts we author, nothing environment-specific
```

A release picks up `values.yaml`, then `<env>.yaml`; each is optional. The helmfile never
reads `deploy/aws/`: the manual AWS setup in helm.md layers `aws/values/<release>/aws.yaml`
over `values.yaml` to keep the AWS settings, and both go away with the AWS clusters.

## Scaleway prerequisites

Created outside this repository, before the first apply:

All of it lives in the `infrastructure` repository, `terraform/scaleway/opendatahub-<env>`:

- `kubernetes`: the Kapsule cluster, tagged `scw-filestorage-csi` for File Storage
  (`sfs-standard`, used by `files`) on a POP2 pool. Autoscaling is set on the pool, and
  Kapsule runs its own metrics-server; neither is deployed from here. The ingress load balancer
  and its IP are created here too, output `ingress_lb_id` goes to `ingress.lbId` (see
  [Replacing the cluster](#replacing-the-cluster)).
- `shared`: the Velero and raw data buckets with one API key each. `velero.bucket` goes
  to the environment file, the rest to the sops file via `from-terraform.py`.
- `../default/dns`: the zone `scw.opendatahub.testingmachine.eu` (project Default), the
  records of the proxies, and the environment's DNS key for cert-manager and external-dns,
  copied by `from-terraform.py`.
- `proxy`: `proxy-opendatahub-test`, the Caddy in front of the cluster's ingress. Its
  hosts are added in `ansible/playbooks/proxy-opendatahub-test.yml` and applied by hand;
  see `ansible/readme.md`, "Scaleway Caddy proxies", in the infrastructure repository.
- `db`: the `timeseries` and `content` PostgreSQL instances, copied to the sops file via
  `from-terraform.py`.
- `../digital/opensearch`, `../digital/loki`: where `fluent-bit` ships the logs, shared by
  all environments and only used where the sops file has `fluentBit` (test so far).

## Tools and access

`deploy/preflight.sh <env>` checks all of the following and says what is missing:

- [helm](https://helm.sh/docs/intro/install/), [helmfile](https://helmfile.readthedocs.io/en/latest/#installation),
  [sops](https://github.com/getsops/sops/releases), [age](https://github.com/FiloSottile/age/releases), `openssl`
- helm plugins: `helmfile init` (installs helm-diff and helm-secrets)
- the age key of the environment (one for test, one for prod), from the password manager, in
  `~/.config/sops/age/keys.txt`; the file holds several keys, one after the other
- kube contexts named `dev-scw` / `scw-odh-prod`. Each environment is pinned to its
  context, so `-e prod` cannot be applied to the test cluster by mistake.

## Secrets

Every key, where it comes from and how to fill it: [deploy/secrets/README.md](../deploy/secrets/README.md).
In short: `init.sh` generates, `from-terraform.py` copies what Terraform created, the rest
is entered with `sops`.

Commit the encrypted file. To rotate a value, edit it with `sops` and apply again. MongoDB
users are updated by the `mongodb-users` job on every change.

When migrating an existing cluster, copy the current values into the file instead of
generating new ones: restored MongoDB volumes still expect the old credentials.

## Apply

```sh
deploy/preflight.sh test
cd deploy
helmfile -e test diff
helmfile -e test apply

# a single release
helmfile -e test apply -l name=files
```

Not in the helmfile: router, raw-writer, raw-writer-2 and raw-data-bridge are deployed by
their workflows in `.github/workflows/odh-v2-core-*.yaml` (`main` to test on Scaleway,
`prod` to AWS for now), ninja-api, bdp-core and analytics by their own repositories. On a new cluster,
run those workflows by hand once the data tier is up.

Hostnames are the final ones. Where DNS already points at the ingress load balancer
(`ingress-opendatahub-test.scw.opendatahub.testingmachine.eu`), the ingress terminates TLS
with an HTTP-01 certificate from the namespaced issuer `letsencrypt-prod`, as on AWS.
DNS-01 does not work for these names: `testingmachine.eu` is on Route 53, out of reach for
the Scaleway solver. A host whose DNS still points to AWS gets no certificate until it moves.

## Logs

`fluent-bit` (DaemonSet in `monitoring`) ships the container logs of every pod to OpenSearch
and Loki in the Digital project, the same lines to both. How long they are kept is chosen per
pod with the label `log-retention`:

| `log-retention` | OpenSearch index | Loki stream | Kept |
|---|---|---|---|
| `10d` | `retention-10d-YYYY.MM.DD` | `{job="kubernetes", log_retention="10d"}` | 10 days |
| `30d`, missing or anything else | `retention-30d-YYYY.MM.DD` | `{job="kubernetes", log_retention="30d"}` | 30 days |
| `90d` | `retention-90d-YYYY.MM.DD` | `{job="kubernetes", log_retention="90d"}` | 90 days |

Set it on the pod template (e.g. a chart's `podLabels`), not on the Deployment. JSON log lines
are parsed into the field `json`; pod labels and annotations are not shipped. Other Loki labels:
`cluster`, `namespace`, `container`. A pod is left out with the annotation
`fluentbit.io/exclude: "true"`.

Deleting is done on the receiving side (infrastructure repository): ISM policies in
`terraform/scaleway/digital/opensearch/ism.tf`, `retention_stream` in
`ansible/files/loki-scw/config.yaml`. A new class needs an entry in both and in the
`retention.lua` of `deploy/values/fluent-bit/values.yaml`.

The release is installed only where the sops file has `fluentBit` (see
[secrets](../deploy/secrets/README.md#fluentbit)); hosts are in
`deploy/values/fluent-bit/<env>.yaml`.

## Growing a volume

Block volumes grow in place, online; they never shrink. A StatefulSet's claim template
cannot be changed, so after patching the claims the StatefulSet is recreated without its
pods. For MongoDB:

```sh
for i in 0 1 2; do
  kubectl -n core patch pvc datadir-mongodb-$i -p '{"spec":{"resources":{"requests":{"storage":"<size>"}}}}'
done
# set persistence.size in values/mongodb/values.yaml to the same size, then
kubectl -n core delete sts mongodb --cascade=orphan
cd deploy && helmfile -e test apply -l name=mongodb
```

The organization's block storage quota (SBS 5K, per zone) caps the total; a resize beyond
it stays pending with `quota exceeded` in the claim's events.

## Replacing the cluster

Deleting the cluster (`delete_additional_resources = true`) also deletes its volumes, so
MongoDB, RabbitMQ, Prometheus and `files` start empty: back up first. It deletes the load
balancers whose name starts with the cluster ID too, **with their IPs**, even reserved
ones. That is why the ingress load balancer and its IP belong to Terraform
(`kubernetes`, `scaleway_lb.ingress`): the cluster only configures its frontends and
backends (`scw-loadbalancer-externally-managed`), and both survive the cluster.

```sh
# 1. the controller removes its frontends and backends from the load balancer
cd deploy && helmfile -e test destroy -l name=ingress-nginx

# 2. new cluster and pool (infrastructure repo)
terraform -chdir=terraform/scaleway/opendatahub-test/kubernetes apply -replace=scaleway_k8s_cluster.main

# 3. kubeconfig of the new cluster under the same context name; the cluster ID is the
#    kubernetes_cluster_id output without its fr-par/ prefix
kubectl config delete-context dev-scw
scw k8s kubeconfig install <cluster-id> region=fr-par
kubectl config rename-context scw-main-eu-01-<cluster-id> dev-scw

# 4. everything else, in one run
deploy/preflight.sh test
cd deploy && helmfile -e test apply
```

The DNS records stay in the zone throughout; external-dns in the new cluster takes over the
ones it owns. The proxy needs no change.

### If step 1 was forgotten

The load balancer and its IP are intact, but the frontends and backends of the deleted
cluster are still on it. The new controller cannot create its own: `helmfile apply` waits
on ingress-nginx until it times out, its Service gets no external IP, and its events show
`failed creating frontend port: 80`. Remove the leftovers; the controller recreates them
for the new nodes within seconds, and the apply continues (or run it again):

```sh
LB=$(terraform -chdir=terraform/scaleway/opendatahub-test/kubernetes output -raw ingress_lb_id)
for f in $(scw lb frontend list zone=fr-par-1 lb-id=${LB#*/} -o json | jq -r '.[].id'); do
  scw lb frontend delete "$f" zone=fr-par-1
done
for b in $(scw lb backend list zone=fr-par-1 lb-id=${LB#*/} -o json | jq -r '.[].id'); do
  scw lb backend delete "$b" zone=fr-par-1
done
```

## Not covered yet

- pomerium: not deployed on Scaleway; it is being retired on AWS too
- notifier (no chart in the repository)
