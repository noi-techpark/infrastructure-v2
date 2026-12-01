<!--
SPDX-FileCopyrightText: NOI Techpark <digital@noi.bz.it>

SPDX-License-Identifier: CC0-1.0
-->

# Secrets

`<env>.yaml` holds every credential of an environment, encrypted with sops for that
environment's age key: one key for test, another for prod, so the test key cannot read prod.
Public halves are in `/.sops.yaml`, private halves in the password manager; locally both go
into `~/.config/sops/age/keys.txt`, one after the other. The `cluster-secrets` release renders it into the cluster.

Filling a new environment, in this order (`deploy/preflight.sh <env>` first confirms the
tools and the age key are in place):

```sh
# 1. generated values; creates the file, never overwrites
deploy/secrets/init.sh deploy/secrets/<env>.yaml

# 2. everything Terraform created (infrastructure repo, terraform/scaleway/opendatahub-<env>)
deploy/secrets/from-terraform.py deploy/secrets/<env>.yaml ../infrastructure/terraform/scaleway/opendatahub-<env>

# 2b. adding a component to an environment that already runs: write only its keys
deploy/secrets/from-terraform.py deploy/secrets/<env>.yaml ../infrastructure/terraform/scaleway/opendatahub-<env> \
  --only catalogPostgres,iamPostgres,catalogS3

# 3. what neither can produce, by hand
sops deploy/secrets/<env>.yaml

# check: lists whatever is still empty
deploy/secrets/init.sh deploy/secrets/<env>.yaml
```

Nothing here prints a secret. To look at one: `sops decrypt --extract '["postgres"]["host"]' deploy/secrets/<env>.yaml`.

## sops and age in short

```sh
# key setup, once: paste the env keys from the password manager, one after the other
mkdir -p ~/.config/sops/age && install -m 600 /dev/null ~/.config/sops/age/keys.txt
$EDITOR ~/.config/sops/age/keys.txt

sops deploy/secrets/test.yaml                                        # edit in $EDITOR, re-encrypted on save
sops decrypt --extract '["rabbitmq"]["password"]' deploy/secrets/test.yaml   # read one value
echo '"new-value"' | sops set --value-stdin deploy/secrets/test.yaml '["rabbitmq"]["password"]'  # write one

# new key for an environment (e.g. someone with access leaves):
age-keygen -o new.txt                  # store it in the password manager, then delete new.txt
# put its public key into /.sops.yaml, then re-encrypt:
sops updatekeys deploy/secrets/test.yaml
```

After a new key, rotate the values themselves too: old versions in git stay readable with the old key.

## Where each value comes from

| Key | Source | Filled by |
|---|---|---|
| `mongodb.rootPassword`, `mongodb.replicaSetKey`, `mongodb.users.*` | random | `init.sh` |
| `rabbitmq.password`, `rabbitmq.erlangCookie` | random | `init.sh` |
| `basicAuth.{tempo,prometheus,rawDataBridge}.{password,htpasswd}` | random, htpasswd via `openssl passwd -apr1` | `init.sh` |
| `velero.accessKey`, `velero.secretKey` | Terraform `shared`, output `access_keys.velero` | `from-terraform.py` |
| `rawS3.bucketName`, `rawS3.accessKeyId`, `rawS3.secretAccessKey` | Terraform `shared`, outputs `buckets.raw`, `access_keys.raw` | `from-terraform.py` |
| `scalewayDns.accessKey`, `scalewayDns.secretKey` | Terraform `default/dns`, output `k8s_dns_opendatahub_<env>_access_key` | `from-terraform.py` |
| `postgres.host`, `postgres.port`, `postgres.readwritePassword`, `postgres.readonlyPassword` | Terraform `db`, outputs `endpoints.timeseries`, `credentials["timeseries/bdp"]`, `credentials["timeseries/bdp_readonly"]` | `from-terraform.py` |
| `tourism.pgconnection` | Terraform `db`, built from `endpoints.content` and `credentials["content/tourism"]` | `from-terraform.py` |
| `catalogPostgres.host`, `catalogPostgres.port`, `catalogPostgres.passwords.{catalog_api,orchestrator,querify}` | Terraform `db`, outputs `endpoints.catalog`, `credentials["catalog/catalog_api"]`, `["catalog/orchestrator"]`, `["catalog/querify"]` | `from-terraform.py` |
| `iamPostgres.host`, `iamPostgres.port`, `iamPostgres.passwords.iam_owner` | Terraform `db`, outputs `endpoints.iam`, `credentials["iam/iam_owner"]` | `from-terraform.py` |
| `catalogS3.bucketName`, `catalogS3.accessKeyId`, `catalogS3.secretAccessKey` | Terraform `shared`, outputs `buckets.catalog`, `access_keys.catalog` | `from-terraform.py` |
| `registry.readToken`, `registry.readWriteToken` | GitHub PATs of `noi-techpark-bot`, `read:packages` / `write:packages` | by hand |
| `oauthCollector.clientSecret` | Keycloak, realm `noi`, client `odh-mobility-datacollector` → Credentials | by hand |
| `fluentBit.opensearchPassword` | Terraform `digital/opensearch`, output `opensearch_fluentbit_password` | by hand, see below |
| `fluentBit.lokiPassword` | Ansible, `fluentbit.loki.password` in `ansible/group_vars/proxyscwtest.yml` (vault) | by hand, see below |

Non-secret values that also come from Terraform live in `deploy/environments/<env>.yaml`:
`ingress.lbId` (`kubernetes` output `ingress_lb_id`) and `velero.bucket`
(`shared` output `buckets.velero`).

### Open Data Hub catalog and IAM

Only for environments where Terraform created them (test so far): `from-terraform.py` fills
`catalogPostgres`, `iamPostgres` and `catalogS3` when the `catalog` and `iam` database
instances and the `catalog` bucket exist, and `init.sh` leaves them out. The chart renders
`catalog-api-`, `catalog-orchestrator-`, `querify-` and `iam-postgres-svcbind` and `catalog-s3`
in `core` only where the host or bucket is set; the users, databases and schemas are in its
`values.yaml`.

### fluentBit

Only for environments that ship logs (test so far): the `fluent-bit` release and its secret
exist only where `fluentBit` is in the sops file, so `init.sh` and `from-terraform.py` leave
it out. Both values are the passwords of the user `fluentbit` that the Caddy access logs on
`proxy-test` already use, from the infrastructure repository:

```sh
# OpenSearch (needs the module's credentials, ../.env there)
terraform -chdir=../infrastructure/terraform/scaleway/digital/opensearch output -json opensearch_fluentbit_password \
  | sops set --value-stdin deploy/secrets/test.yaml '["fluentBit"]["opensearchPassword"]'

# Loki: the basic auth of the proxy's Loki site; prints the password, paste it with sops
(cd ../infrastructure/ansible && ansible localhost -m debug -a var=fluentbit.loki.password \
  -e @group_vars/proxyscwtest.yml --ask-vault-pass)
sops deploy/secrets/test.yaml
```

## Scaleway API keys must not expire

The Velero, raw data and DNS keys are used by the cluster unattended, so they are created
**without an expiry**. This requires the organization IAM security setting
`MaxAPIKeyExpirationDuration` to stay unlimited. With a limit, Scaleway gives new keys an
expiry, the keys stop working when it passes, and every Terraform plan shows them being
replaced.

## Migration from AWS

The test environment currently shares the registry tokens and the collector Keycloak client secret
with the AWS test cluster; they were copied with

```sh
deploy/secrets/from-aws-cluster.py deploy/secrets/test.yaml dev
```

Issue separate ones for Scaleway before the AWS cluster goes away, or revoking the AWS
credentials breaks this environment too.
