# Strata on AWS

CDK (TypeScript) project that deploys **MonoFS** and **Guardian** to **ECS Fargate** via CloudFormation.

## Architecture

```
                          internet
                             │
                     ┌───────▼────────┐
                     │   ALB (HTTP)    │
                     │ /monofs  /*     │
                     └───┬────────┬────┘
                         │        │
          ┌──────────────▼──┐  ┌─▼──────────────┐
          │  monofs-router   │  │   guardiand     │
          │  HTTP:8080       │  │   HTTP:8090     │
          └──┬───────┬───────┘  └─────────────────┘
             │       │
             │       │    guardianctl / pusher
             │       └──────────┐
             │                  ▼
             │          ┌───────────────┐
             │          │  NLB (public)  │
             │          │ 9090 / 9000    │
             │          └───────┬───────┘
             │                  │
     ┌───────▼──┐ ┌────────────▼┐
     │  server   │ │  fetcher    │
     │  :9000    │ │  :9200      │
     │  :7000    │ └─────────────┘
     │  :9100    │
     └───┬───────┘
         │
    ┌────▼────┐   ┌──────────┐
    │   EFS   │   │    S3     │
    │ (data)  │   │ (blobs)   │
    └─────────┘   └──────────┘

The ALB serves HTTP UI/API traffic. The internet-facing NLB exposes MonoFS
gRPC (`:9090` router, `:9000` server) for `guardianctl` and pushers; the MonoFS
token is required on every RPC, and ingress is restricted to the VPC CIDR
unless `dataPlaneIngressCidrs` is set. All services run in private subnets
behind a NAT gateway. Service Connect provides internal DNS (`strata.local`).
```

## Prerequisites

- **AWS account** with IAM permissions to create VPC, ECS, EFS, S3, Secrets Manager, IAM, ALB, CloudWatch
- **AWS CLI** installed and configured (`aws configure` or `aws sso login`)
- **Node.js** >= 18
- **Docker** (running, with BuildKit) — CDK builds Docker images locally and pushes to ECR
- Network access to GitHub and the Go module proxy during image builds

The scripts use `AWS_PROFILE` and default to the `default` profile. Select a
different profile explicitly:

```bash
export AWS_PROFILE=my-profile
export AWS_REGION=us-east-1
```

Bootstrap CDK in your account (once per account/region):

```bash
npm run bootstrap
```

## Quick Start

```bash
npm install

# cdk.json enables SSO (deploySSO=true). Supply a Cognito-valid password,
# or override with -c deploySSO=false for a throwaway stack.
export STRATA_DEMO_PASSWORD='StrataDemo!2026'   # 14+ chars, upper/lower/digit/symbol

npm run synth  -- -c demoUserPassword="$STRATA_DEMO_PASSWORD"
npm run diff   -- -c demoUserPassword="$STRATA_DEMO_PASSWORD"
npm run deploy -- -c demoUserPassword="$STRATA_DEMO_PASSWORD"
```

`deploySSO=true` without `demoUserPassword` fails at synth time. The stack's
synth check requires at least 12 characters, but Cognito enforces 14+ with
upper/lowercase, digit, and symbol — use a password that satisfies Cognito.

## Container sources

This repository is standalone: `docker/` contains only Dockerfiles and
`docker/fetch-source.sh`. Each Dockerfile fetches the pinned public Strata
source repositories (`monofs`, `guardian`, `doctor`, `kvs`, `cfg`) at build
time, so no sibling checkout is required.

The refs are declared as `ARG` values at the top of each Dockerfile. To move to
a newer source revision, update the relevant `*_REF` values:

```bash
grep -n "ARG .*_REF" docker/*.Dockerfile
```

You can also override them per build (`--build-arg MONOFS_REF=<sha>`).

## Observability plane (Doctor + OTLP gateway + VPC Lattice)

`ObservabilityStack` adds the AWS-hosted trace plane:

- `doctor-ingest` (OTLP 4317/4318 → MonoFS)
- `doctor-query` (UI/API 18080, served through the Strata CloudFront edge with
  Cognito OIDC when SSO is enabled)
- `guardian-otlp-gateway` (OTLP receiver → Doctor)
- VPC Lattice service network `strata-observability` and service `strata-otlp`
- optional AWS RAM share for workload accounts

```bash
npx cdk deploy StrataStack ObservabilityStack \
  -c deploySSO=true \
  -c demoUserPassword='<14+ chars, upper/lower/digit/symbol>' \
  -c deployObservability=true \
  -c deployAwsPusher=false \
  -c deployDemoStack=false \
  -c otlpPartition= \
  -c latticePrincipalAccounts=111111111111,222222222222
```

Outputs: `OtlpServiceDns`, `OtlpServiceNetworkArn`,
`OtlpIngestTokenSecretArn`, `DoctorQueryUrl`, `DoctorAccessMode`.
`StrataStack` also outputs `GuardianAccessPolicyTokenSecretArn` and
`DoctorUrl`.

`ClientVpnStack` is optional and is used by the AWS control-plane demo to
connect a local kind workload to the private Lattice OTLP gateway. It requires
imported ACM server/client-CA certificates:

```bash
scripts/client-vpn-certs.sh --profile default --region us-east-1 \
  --out-dir ./clientvpn

npx cdk deploy ClientVpnStack \
  -c deploySSO=true \
  -c demoUserPassword='<14+ chars, upper/lower/digit/symbol>' \
  -c deployObservability=true \
  -c deployClientVpn=true \
  -c vpnServerCertificateArn=<server-arn> \
  -c vpnClientRootCertificateArn=<client-ca-arn>
```

See [Guardian architecture §10](https://github.com/radryc/guardian/blob/main/docs/architecture.md#10-aws-subsystem)
and [Doctor architecture](https://github.com/radryc/doctor/blob/main/docs/architecture/overview.md)
for the control-plane profiles and the wire contracts.

## Configuration

Toggles are read from CDK context: the values in `cdk.json` under `context`,
overridden per deploy with `-c`. The defaults below match `cdk.json` plus the
code-level fallbacks:

| Key | Default | Description |
|---|---|---|
| `deployMonofsServer` | `true` | MonoFS storage node |
| `deployMonofsRouter` | `true` | ALB-exposed HTTP/gRPC router |
| `deployMonofsFetcher` | `true` | S3 blob fetcher |
| `deployMonofsRegistry` | `false` | OCI registry proxy (pull-through cache) |
| `deployMonofsSearch` | `false` | Search index |
| `deployGuardian` | `true` | Guardian control plane |
| `deployAwsPusher` | `true` | Per-account AWS pusher (`AwsPusherStack`) |
| `deployAwsObserve` | `true` | EventBridge + SQS CloudFormation observation in `AwsPusherStack` |
| `deployDemoStack` | `true` | Demo stack (`DemoStack`) for scan/import/deploy |
| `deployObservedPusher` | `false` | Self-contained observed-only pusher (`AwsObservedPusherStack`) |
| `deploySSO` | `true` | Amazon Cognito SSO for MonoFS + Guardian |
| `requireMfa` | `true` | Require TOTP MFA for Cognito users (`false` downgrades to optional) |
| `acmCertificateArn` | empty | ACM cert ARN for the ALB `:443` listener; enables HTTP→HTTPS redirect and `HTTPS_ONLY` CloudFront origins. Without it, plaintext HTTP is used and synth warns |
| `allowPublicDataPlane` | `false` | Expose MonoFS gRPC (`9000`/`9090`) and the Doctor origin (`8080`) to `0.0.0.0/0` |
| `dataPlaneIngressCidrs` | VPC CIDR | Comma-separated CIDRs allowed to reach the data-plane ports when public exposure is off |
| `serverCount` | `1` | MonoFS server replicas |
| `routerCount` | `1` | MonoFS router replicas |
| `fetcherCount` | `1` | Fetcher replicas |
| `guardianCount` | `1` | Guardian replicas |
| `deployObservability` | `true` | Doctor + OTLP gateway + VPC Lattice |
| `deployClientVpn` | `false` | AWS Client VPN for local kind → AWS in the AWS control-plane demo |
| `otlpPartition` | empty | Fixed partition for a per-partition gateway; empty preserves app value |
| `otlpStampAccount` | `false` | Stamp account/region when the gateway is in the workload account |
| `latticePrincipalAccounts` | empty | Comma-separated accounts to share the Lattice service network with |
| `otlpGatewayReplicas` | `1` | OTLP gateway replicas |
| `doctorIngestReplicas` | `1` | Doctor ingest replicas |
| `doctorQueryReplicas` | `1` | Doctor query replicas |
| `doctorFederationEnabled` | `false` | Enable Doctor's multi-account AWS read catalog |
| `doctorFederationCatalogJSON` | empty | Inline federation catalog (ECS) |
| `doctorFederationTokenSecrets` | empty | JSON map of catalog `token_env` -> Secrets Manager ARN |
| `fleetTargetAccounts` | empty | Comma-separated accounts for `AwsPusherFleetStack` |
| `fleetAssumeRoleName` | `GuardianCdkDeployRole` | Role assumed by fleet pushers in target accounts |
| `awsReadEndpoint` | empty | Legacy single pusher read API URL |
| `awsReadTokenSecretArn` | empty | Secret ARN for the legacy read API token |

Override on the CLI:

```bash
npx cdk deploy -c deployMonofsSearch=true -c serverCount=3
```

## SSO (Amazon Cognito)

Enable SSO to require authentication for Guardian UI and MonoFS router:

```bash
npm run deploy -- -c deploySSO=true -c demoUserPassword='<14+ chars, upper/lower/digit/symbol>'
```

`deploySSO=true` requires `demoUserPassword`; synth enforces 12+ characters and
Cognito enforces 14+ with upper/lowercase, digit, and symbol. Use a password
that satisfies both.

This provisions:
- **Cognito User Pool** (email-based sign-in)
- **App Client** (OIDC authorization code flow + PKCE)
- **Hosted UI** at `https://strata-<account>.auth.<region>.amazoncognito.com`
- **Client secret** stored in Secrets Manager (`strata/cognito/client-secret`)
- **Demo identities** `usera@example.com`, `userb@example.com`, and
  `admin@example.com` (username `akadmin`), all with the supplied permanent
  password

### Create users

The stack seeds the three demo identities above. To add more, use the AWS
Console:

1. Go to **Cognito** → **User pools** → `strata`
2. Click **Users** → **Create user**
3. Enter email (this is what grants match), set a temporary password
4. User signs in at the hosted UI → sets permanent password

### How it works

- Guardian UI (`/auth/login`) redirects to Cognito hosted UI
- After sign-in, Cognito redirects back to `/auth/callback` with an auth code
- Guardian exchanges the code for tokens and sets a session cookie
- MonoFS router (`/monofs/auth/login`) does the same via `/monofs/auth/callback`
- API calls use `Authorization: Bearer <id_token>` header
- Default grant: `admin@example.com` is an admin for the bootstrap partition
  list in `access/base.yaml`; other subjects get only the scopes they declare

### Access policy

Authorization comes from the repo-managed access policy
(`access/envs/<env>.yaml`) published to Guardian. Add subjects and scopes there;
roles are `viewer` (read) → `ingester` (read+write) → `maintainer`
(read+write+deploy) → `admin` (all actions on the listed resources). A wildcard
admin is global; explicit partition lists are scoped.

### Without SSO

The static `MONOFS_TOKEN` from Secrets Manager remains available as a break-glass mechanism. Both auth paths work simultaneously.

## Encryption Key

CDK **auto-generates** the MonoFS encryption key (64 hex characters) when the
stack creates the `strata/monofs/encryption-key` secret. No pre-deploy step is
required for a new stack.

Do **not** overwrite this secret after data exists: the key encrypts the stored
blobs, and changing it makes existing content unreadable. If you are migrating
from an externally managed key, set it before the services start:

```bash
aws secretsmanager put-secret-value \
  --secret-id strata/monofs/encryption-key \
  --secret-string "$(openssl rand -hex 32)"
```

`EncryptionKeySecretArn` in the stack outputs points at the generated secret.

### Post-quantum encryption (`tlsPqc`, `pqSecretArn`, `pqRequireCommitSig`)

Every ECS container in `StrataStack` and `ObservabilityStack` sets `STRATA_TLS_PQC=preferred` by default (`off | preferred | required`), negotiating hybrid ML-KEM TLS 1.3 (`X25519MLKEM768`, `SecP256r1MLKEM768`, `SecP384r1MLKEM1024`) when TLS is active. To enforce strict post-quantum TLS and inject a Secrets Manager `strata-pq` JSON secret (`at-rest.kem.json`, `at-rest.dek.wrapped.b64`, `verifier.json`) into MonoFS router and fetcher:

```bash
npm run deploy -- \
  -c tlsPqc=required \
  -c pqSecretArn=arn:aws:secretsmanager:$AWS_REGION:$ACCOUNT:secret:strata-pq-xxxxxx \
  -c pqRequireCommitSig=true \
  -c demoUserPassword="$STRATA_DEMO_PASSWORD"
```

## Resources Created

| Resource | Details |
|---|---|
| **VPC** | 2 AZs, public + private subnets, 1 NAT gateway |
| **ECS Cluster** | `strata`, Fargate, Container Insights enabled |
| **ECS Services** | monofs-server, monofs-router, monofs-fetcher, guardiand (+ optional registry, search) |
| **ALB** | Internet-facing; HTTP `:80` (HTTPS `:443` when `acmCertificateArn` is set) |
| **NLB** | Internet-facing MonoFS gRPC `:9090` (router) and `:9000` (server); VPC-CIDR ingress by default |
| **CloudFront** | App edge when SSO is enabled; a separate distribution fronts Doctor in `ObservabilityStack` |
| **EFS** | Encrypted, lifecycle to IA after 14 days, access points for server/fetcher/search |
| **S3** | `monofs-blobs-{account}-{region}`, versioned, encrypted, 30-day noncurrent expiration |
| **Secrets Manager** | `strata/monofs/encryption-key`, `strata/monofs/token`, `strata/guardian/access-policy-token`, plus SSO and observability tokens |
| **CloudWatch** | `/ecs/strata`, `/ecs/strata-observability`, `/ecs/strata-pusher`; 14-day retention, destroyed on teardown |
| **IAM** | Execution roles and task roles with least-privilege permissions |
| **Security Groups** | ALB/NLB, MonoFS (internode + ingress), Guardian, EFS |
| **Cognito** (SSO) | User Pool, App Client, Hosted UI domain, client secret in Secrets Manager |

## Outputs

After deployment, `cdk deploy` prints:

| Output | Purpose |
|---|---|
| `AlbDnsName` | ALB DNS name (origin for the Guardian and MonoFS routes) |
| `AppUrl` | User-facing base URL — CloudFront when SSO is on, otherwise the ALB |
| `MonofsUrl` | MonoFS UI at `<AppUrl>/monofs/` |
| `MonofsTokenSecretArn` | Secret ARN for the static `MONOFS_TOKEN` |
| `MonofsRouterEndpoint` | Router NLB endpoint (`<dns>:9090`) |
| `EcsClusterName` | ECS cluster name (`strata`) |
| `BlobBucketName` | S3 bucket for blob storage |
| `EfsFileSystemId` | EFS filesystem ID |
| `EncryptionKeySecretArn` | Secret ARN for the encryption key |
| `GuardianAccessPolicyTokenSecretArn` | Secret ARN for Guardian access-policy publishing |
| `DoctorUrl` | Doctor UI/API URL (SSO + observability enabled) |
| `CognitoUserPoolId` (SSO) | Cognito User Pool ID |
| `CognitoClientId` (SSO) | Cognito App Client ID |
| `CognitoHostedUIUrl` (SSO) | Cognito hosted UI URL |
| `CognitoLoginUrl` (SSO) | Prebuilt hosted-UI login URL |
| `DemoUsers` (SSO) | Seeded demo identities |

## Account observability (CloudWatch + X-Ray → Grafana)

Deploying `AwsPusherStack` enables the per-account read-only observability API
that Doctor federates into Grafana (CloudWatch PromQL, Logs Insights, X-Ray).
See the AWS read API section of
[Guardian architecture](https://github.com/radryc/guardian/blob/main/docs/architecture.md#101-aws-read-api)
for what is provisioned automatically and the remaining wiring steps.

## CloudFormation observation (observed intents)

`AwsPusherStack` also provisions an EventBridge rule and SQS queue
(`guardian-aws-observe`, plus a DLQ) that carry CloudFormation stack status and
drift detection events to the pusher. Guardian pulls the resulting observed
state from the pusher read API and reports drift against the CDK app stored in
MonoFS. See [Guardian architecture §10.3](https://github.com/radryc/guardian/blob/main/docs/architecture.md#103-observed-mode).
Disable with `npx cdk deploy -c deployAwsObserve=false`.

## Useful Commands

```bash
npm run deploy   # deploy the stack (add -c demoUserPassword=... while SSO is on)
npm run destroy  # tear down the stack
npm run synth    # synthesize CloudFormation
npm run diff     # show changes vs the deployed stack
```

## Directory Structure

```
.
├── bin/
│   └── strata.ts                  # CDK app entry point
├── lib/
│   ├── README.md                  # Customer onboarding & Sentinel alarm constructs
│   ├── docker-assets.ts           # Shared Docker image asset helper
│   ├── strata-stack.ts            # MonoFS + Guardian (VPC, ECS, ALB, EFS, S3, IAM, …)
│   ├── observability-stack.ts     # Doctor + OTLP gateway + VPC Lattice
│   ├── aws-pusher-stack.ts        # Per-account observability/read API pusher
│   ├── aws-pusher-fleet-stack.ts  # Multi-account pusher fleet
│   ├── aws-observed-pusher-stack.ts
│   ├── client-vpn-stack.ts
│   ├── demo-stack.ts
│   ├── guardian-observe.ts        # Customer onboarding construct
│   ├── sentinel-alarms.ts         # Default CloudWatch alarm pack
│   └── guardian-constructs/
│       └── index.ts
├── docker/
│   ├── fetch-source.sh            # Fetches a pinned public source repo
│   └── *.Dockerfile               # Standalone image builds
├── scripts/
│   ├── client-vpn-certs.sh
│   └── client-vpn-config.sh
├── templates/                     # Guardian AWS asset templates
├── test/                          # Jest unit/snapshot tests
├── cdk.json                       # CDK configuration & context toggles
├── deploy.sh                      # Helper deploy script
├── wipe.sh                        # Helper teardown script
├── package.json                   # Dependencies & scripts
└── tsconfig.json                  # TypeScript config
```

## Teardown

```bash
npm run destroy
```

Note: The S3 bucket, EFS filesystem, and CloudWatch log groups have
`removalPolicy: DESTROY`, so they are deleted. Secrets Manager secrets have no
explicit removal policy and default to **RETAIN** — delete them manually if you
want a clean account:

```bash
aws secretsmanager delete-secret --secret-id strata/monofs/encryption-key --force-delete-without-recovery
aws secretsmanager delete-secret --secret-id strata/monofs/token --force-delete-without-recovery
aws secretsmanager delete-secret --secret-id strata/guardian/access-policy-token --force-delete-without-recovery
# plus any SSO/observability/pusher tokens listed in the stack outputs
```
