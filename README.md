# MetalLB Operator

[![Get it from the Charmhub](https://charmhub.io/metallb/badge.svg)](https://charmhub.io/metallb)

## Overview

MetalLB offers a software network load balancing implementation that allows for
LoadBalancing services in Kubernetes. Upstream documentation for MetalLB can be
found at <https://metallb.universe.tf/>

The charm currently supports MetalLB Layer 2 mode. 

The official documentation for this charm and how to use it with Kubernetes
can be found at <https://ubuntu.com/kubernetes/docs/metallb>.

## Configuration

The `namespace` config option allows users to specify a namespace that the MetalLB resources will be deployed into when
first installed. This namespace will be created by the charm and should not exist before deployment. 
It defaults to `metallb-system`, as this is the upstream default. 

The `image-registry` config option sets the image registry used for any MetalLB pods. It defaults to 
`ghcr.io/canonical/cdk`. Note that this charm is workload-less, so there are no OCI-image resources associated with
it, as the charm simply applies a manifest via the Kubernetes API. You will need to use a registry that contains 
the speaker and controller images required by the upstream manifest. 

The `metallb-release` config option controls what version of the manifest to deploy. It defaults to `v0.13.10`;
`v0.13.12`, `v0.14.9`, `v0.15.3` and `v0.16.2` are also bundled.
BGP on Kubernetes 1.36 requires `metallb-release=v0.16.2`: the `v0.13.10`-`v0.15.3` BGP CRDs use int32 ASN formats that
Kubernetes 1.36 rejects ([metallb/metallb#3034](https://github.com/metallb/metallb/issues/3034)); `v0.16.2` removes `AddressPool`,
so migrate `AddressPool` resources first.

The `iprange` config option specifies IP ranges and CIDRs that load-balancer services will consume. 
This should be a comma-separated list of hyphenated IP address ranges or CIDRs. 

### Upgrading MetalLB

Read the upstream [release notes](https://github.com/metallb/metallb/blob/v0.16.2/website/content/release-notes/_index.md)
before changing `metallb-release`. The `v0.14.9` and later manifests drop the legacy `AddressPool` API, so recreate any
`AddressPool` objects as `IPAddressPool` and `L2Advertisement` first; the pool created from `iprange` already uses them.
The charm does not delete resources dropped from newer manifests, such as the `addresspools.metallb.io` CRD.
In `v0.16.2` the speakers serve metrics over HTTPS on host port 9120 and health probes on host port 17472, and old and
new speakers cannot gossip with each other, so L2 announcements may move until every speaker is updated.

## Switching from the old pod-spec metallb-controller and metallb-speaker charms to the new charm

With the old pod-spec charms, you would typically create a model named metallb-system and deploy the charms into that. 
To begin using the new charm, you can create a new model (called whatever you prefer, just not metallb-system) and deploy the new charm. You will 
need to supply a `namespace` config option with something other than `metallb-system` (as that namespace already contains
a MetalLB installation) so that the new Metallb resources can be created in that. Once the charm comes up, the new 
MetalLB installation will take over managing existing LoadBalancer services, and the model containing the old charms 
can be deleted. 

## Filing bugs

Please file bugs at https://bugs.launchpad.net/operator-metallb.

## Building the charm

The charms can be built locally using [charmcraft][]:

```bash
charmcraft pack 
```

## Testing locally

The easiest way to test MetalLB locally is with [MicroK8s][]. Note that
MicroK8s and Juju are not strictly build dependencies, so you may need
to install them yourself:

```bash
snap install juju --classic
snap install microk8s --classic
sudo usermod -aG microk8s $USER
newgrp microk8s
microk8s.enable dns storage
```

Once that is done, you can bootstrap a Juju controller into MicroK8s and deploy a locally-packed charm

```bash
juju bootstrap microk8s
juju add-model metallb
charmcraft pack
juju deploy <charm-file-name>
```

<!-- Links -->
[charmcraft]: https://github.com/canonical/charmcraft/
[MicroK8s]: http://microk8s.io/
