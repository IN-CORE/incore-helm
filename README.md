# IN-CORE

[IN-CORE](https://incore.ncsa.illinois.edu/), run your scientific analyses that model the impact of natural hazards on a
community and the resilience of those communities.

The National Institute of Standards and Technology (NIST) funded the multi-university five-year Center of Excellence for
Risk-Based Community Resilience Planning (CoE), headquartered at Colorado State University, to develop the measurement 
science to support community resilience assessment. Measurement science is implemented on a platform called
Interdependent Networked Community Resilience Modeling Environment (IN-CORE). On IN-CORE, users can run scientific
analyses that model the impact of natural hazards and resiliency against the impact on communities. The IN-CORE
platform is built on a Kubernetes cluster with Docker container technology.

## TL;DR;

```bash
$ helm repo add ncsa https://opensource.ncsa.illinois.edu/charts/
$ helm install incore ncsa/incore
```

For changes see [CHANGELOG](CHANGELOG.md).

## Introduction

This chart bootstraps the IN-CORE  deployment on a [Kubernetes](http://kubernetes.io) cluster using the
[Helm](https://helm.sh) package manager.

## Prerequisites

- Kubernetes 1.16+
- helm 3
- PV provisioner support in the underlying infrastructure

## Installing the Chart

To install the chart with the release name `my-release`:

```bash
$ helm install --name my-release ncsa/incore
```

The command deploys IN-CORE  on the Kubernetes cluster in the default configuration. The [configuration](#configuration) section lists the parameters that can be configured during installation. This will also install MongoDB, RabbitMQ, elasticsearch as well as some extractors.

> **Tip**: List all releases using `helm list`
> **Note**: Using the jupyterhub helm chart, you can also run an instance of jupyterhub in your cluster

## Uninstalling the Chart

To uninstall/delete the `my-release` deployment:

```bash
$ helm delete my-release
```

The command removes all the Kubernetes components associated with the chart and deletes the release.

## Configuration

Needs to be written

The following table lists the configurable parameters of the IN-CORE chart and their default values.

| Parameter                            | Description                                      | Default                                                 |
| ------------------------------------ | ------------------------------------------------ | -------------------------------------------------------
| ingress.hosts[0].host | ingress rule for incore  | incore.example.com
| ingress.traefik | Use Traefik V2 middleware | false

Specify each parameter using the `--set key=value[,key=value]` argument to `helm install`. Or more convenient
use a YAML file that specifies the values for the parameters can be provided while installing the chart. For example,

```bash
$ helm install --name my-release -f values.yaml ncsa/incore
```

Since the ingress hostname is used in multiple places, it is recommended to use
a variable in yaml to copy this information. For example:

```yaml
hostname: &hostname incore-tst.ncsa.illinois.edu

ingress:
  hosts:
    - host: *hostname

      
keycloak:
  ingress:
    rules:
      - host: *hostname
        paths:
          - /auth/
```

> **Tip**: You can use the default [values.yaml](values.yaml) to find the names of all options

## Security

Everything the chart creates satisfies the `restricted` Pod Security Standard,
except DataWolf. Containers run as these users:

| Workload | User |
|---|---|
| frontend, studio, playbooks, documentation (nginx) | 101 |
| data, dfr3, hazard, project, semantics, space (jetty) | 999 |
| auth, approval, plotting, maestro, maestro user sync | 1000 |
| keycloak, mongodb, postgresql | 1001 |

The nginx pods set the `net.ipv4.ip_unprivileged_port_start` sysctl to listen on
port 80 (Kubernetes 1.22 or newer).

**DataWolf** is not compliant. Its image writes to folders owned by root, so the
server still runs as root (without capabilities), and the DataWolf chart does not
let us set a security context on its init container and test pod. A namespace
that *enforces* `restricted` will reject these pods, and the chart does not
control the security context of the jobs DataWolf starts.

### Upgrading from 1.40.0 or earlier

Files on existing volumes belong to root. Kubernetes changes the group of the
files (`fsGroup`) for storage drivers that support it, but NFS and hostPath
volumes usually do not. In that case change the owner before upgrading:

| Volume | Command |
|---|---|
| data | `chown -R 999:999` |
| plotting | `chown -R 1000:1000` |

The data volume can be large, so the first start after the upgrade may be slow.

## Keycloak signup approval

Keycloak runs the [signup-approval plugin](https://github.com/IN-CORE/keycloak-approval-plugin)
by default: new signups are held until a member of the `user-approvers` group approves them. An
init container copies the plugin JAR from `keycloak.approvalPlugin.image` into Keycloak's
`providers/` folder. The JAR also carries `incore-theme` (login and email theme), which replaces
the `incorencsa/keycloak-theme` image of earlier chart versions.

The image is private, so it needs a pull secret (below). `keycloak.approvalPlugin.enabled: false`
runs plain Keycloak instead: no init container, no plugin, no `incore-theme` (Keycloak's built-in
themes) and no pull secret needed.

| Value | Default | |
|---|---|---|
| `keycloak.approvalPlugin.enabled` | `true` | `false` = plain Keycloak |
| `keycloak.approvalPlugin.image` | `ghcr.io/in-core/keycloak-approval-plugin:1.0.0` | private; must be built for the Keycloak version in `keycloak.image.tag` |
| `keycloak.image.pullSecrets` | `[]` | add a `docker-registry` secret for `ghcr.io` (GitHub token with `read:packages`) to pull the plugin image; not needed when the plugin is off |
| `keycloak.approvalPlugin.approvedGroup` | `incore_user` | group approved users join |
| `keycloak.approvalPlugin.loginUrl` | `https://<keycloak.ingress.hostname>/login` | login link in the welcome email |
| `keycloak.approvalPlugin.extraEnv` | `{}` | other plugin settings (`KC_SPI_AUTHENTICATOR_SIGNUP_HOLD_FOR_APPROVAL_*`) |

The plugin settings reach Keycloak through the ConfigMap `<release>-keycloak-approval`
(`keycloak.extraEnvVarsCM`; empty when the plugin is off), so you can still set your own
`keycloak.extraEnvVars`. Set `keycloak.ingress.hostname` (or `loginUrl`) to your public host name.
Loading the plugin changes nothing for users until the realm is configured; see the plugin's
[DEPLOY.md](https://github.com/IN-CORE/keycloak-approval-plugin/blob/main/DEPLOY.md). Before
turning it off on a realm that uses it, unbind the approval flow and set the realm's login and
email themes back to a built-in theme (DEPLOY.md, "Rolling back").

## Persistence

IN-CORE will use a persistent storage to store all data that is uploaded as well as is generated.

### Existing PersistentVolumeClaims

1. Create the PersistentVolume
1. Create the PersistentVolumeClaim
1. Install the chart

For an example of using existing PVC, see the file [incore-pvc.yaml](incore-pvc.yaml).

## License

This project is licensed under the [Mozilla Public License 2.0](https://www.mozilla.org/MPL/2.0/). See [LICENSE](LICENSE).
