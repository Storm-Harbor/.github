<div align="center">
  <img src="https://raw.githubusercontent.com/Storm-Harbor/.github/master/profile/assets/storm-harbor-banner-v2.svg" width="100%" alt="Storm Harbor — Recovery stops being a promise." />
</div>

**Storm Harbor** is an open-source project that helps teams practise disaster recovery and decide when a service is ready to reopen.

[Website](https://stormharbor.io/) · [Harbor Lens demo](https://lens.stormharbor.io/) · [Getting Started](https://storm-harbor.github.io/storm-harbor-control-plane/getting-started/) · [English documentation](https://storm-harbor.github.io/storm-harbor-control-plane/) · [Roadmap](https://github.com/Storm-Harbor/storm-harbor-control-plane/issues/63) · [Development issues](https://github.com/Storm-Harbor/storm-harbor-control-plane/issues)

For general questions, partnerships or sponsorship, email [hello@stormharbor.io](mailto:hello@stormharbor.io). To report a vulnerability, follow the [security policy](https://github.com/Storm-Harbor/.github/blob/master/SECURITY.md).

## Checkout is back in 24 minutes. Would you reopen it?

Imagine a store with a 30-minute recovery target and a five-minute limit on lost orders. Checkout works again after 24 minutes. Only four minutes of orders are at risk. Both targets pass, but an emergency account still has access that should have expired. **The service owner keeps checkout closed.**

**Try it today.** Run the [guided tabletop exercise](https://storm-harbor.github.io/storm-harbor-control-plane/getting-started/guided-exercise/) to practise the data-loss decision, or explore a simulated journey in [Harbor Lens](https://lens.stormharbor.io/). Both use fictional data.

**What we are designing.** The [cyber resilience proposal](https://github.com/Storm-Harbor/storm-harbor-control-plane/issues/81) adds the security decision in this example. Teams could review exposure to cyberattacks on its own or alongside a recovery exercise. The report would distinguish verified safeguards, known gaps and missing evidence. A person would decide whether to proceed.

Open source covers isolated exercises. Managed corporate oversight and live incident recovery are reserved for a separate commercial offering.

## Your infrastructure. Your choices.

Organizations keep their repositories, infrastructure, credentials, knowledge and recovery evidence under their own control. Public project code and examples do not require customer projects to become public.

The provider-independent model targets **AWS, Azure, DigitalOcean, Oracle Cloud Infrastructure and GCP** through versioned adapters. Source-to-target compatibility must be verified for data, identity, networking and services. GCP is the first concrete target-design example; production cloud adapters are still being built.

The product website offers **25 language and regional options**, including right-to-left Arabic, Hebrew and Urdu. Technical documentation is maintained in **English**.

## A private, YAML-driven journey

The planned GitHub App will work with selected repositories. Teams can keep exercise journeys in one private configuration repository or separate them by department. Pinned **Go executors** will run in GitHub Actions on hosted runners or isolated customer-owned runners.

**Configure → validate → plan → approve → rehearse → verify → review gaps → retest.**

GitHub owns reviewed desired state. Cloud APIs, Terraform state backends, backup stores, vaults and evidence stores retain authority over their own data. Each approved run must freeze its configuration, source revisions and adapter/controller versions.

- **Scoped access:** organization/project authorization is established independently of YAML.
- **External secrets** stay in customer-controlled vaults. YAML holds logical references. Protected workflows require short-lived federated identity.
- **Isolated targets** can be new or existing sandboxes in an approved environment and region. Cleanup is limited to resources the exercise demonstrably owns.
- **Optional private AI/RAG/CLI:** projects choose their own integrations and retain their knowledge. AI cannot grant permissions or approve recovery.
- **Extensible resources and controllers:** custom kinds and Go controllers are planned, including native Kubernetes CRDs through an adapter.
- **Go 1.26.x:** the official runtime line for applications, APIs, controllers, agents, CLIs and SDKs.

Read the [YAML guide](https://storm-harbor.github.io/storm-harbor-control-plane/getting-started/yaml/), [policies and journey](https://storm-harbor.github.io/storm-harbor-control-plane/getting-started/policies-and-journey/), [GCP targets](https://storm-harbor.github.io/storm-harbor-control-plane/getting-started/gcp-targets/) and [external secrets design](https://storm-harbor.github.io/storm-harbor-control-plane/architecture/external-secrets/).

## What is available

| Component | Current boundary |
| --- | --- |
| Public website and English documentation | Published, with Getting Started, YAML examples, policies, journey and target guidance |
| Go recovery contracts | Implemented in source: strict bounded YAML/schema validation, trusted-scope matching, logical secret references and target lifecycle checks; no external operations |
| Safe simulations | Credential-free, GCP-shaped Node.js simulations; no cloud mutation |
| [Storm CLI v0.1.0-alpha.2](https://github.com/Storm-Harbor/storm-harbor-control-plane/releases/tag/v0.1.0-alpha.2) | Validate YAML and compare declared intent offline with `storm digest` |
| [Harbor Lens](https://lens.stormharbor.io/) | Explore simulated journeys with synthetic data |
| GitHub App, recovery executor and identity/vault adapters | Planned runtime integrations |
| Cyber resilience assessments, continuous controllers and Kubernetes CRDs | Planned. The demo and CLI cannot assess a live environment |

Offline configuration validation does not authenticate a caller, authorize a cloud operation or prove a service can recover. Runtime consumers must adopt validated, published immutable contract versions. See the [contract repository and release availability](https://github.com/Storm-Harbor/storm-lib-recovery-contracts) and the [roadmap](https://storm-harbor.github.io/storm-harbor-control-plane/roadmap/).

## Repositories and community

| Repository | Responsibility |
| --- | --- |
| [storm-harbor-control-plane](https://github.com/Storm-Harbor/storm-harbor-control-plane) | Go CLI, English documentation, adoption guides, schemas and safe simulations |
| [harbor-lens](https://github.com/Storm-Harbor/harbor-lens) | Open-source console and synthetic exercise preview |
| [storm-lib-recovery-contracts](https://github.com/Storm-Harbor/storm-lib-recovery-contracts) | Shared Go configuration contracts, strict YAML validation and safe typed errors |
| [storm-harbor-app](https://github.com/Storm-Harbor/storm-harbor-app) | Static multilingual product website and transitional application scaffold |
| [.github](https://github.com/Storm-Harbor/.github) | Organization profile, engineering guidance, contribution and security policies, and funding information |

Start with the [contribution guide](https://github.com/Storm-Harbor/.github/blob/master/CONTRIBUTING.md) and [maintainer roster](https://github.com/Storm-Harbor/.github/blob/master/MAINTAINERS.md). Examples and contributions must use synthetic data and protect private repositories, knowledge and operational evidence.

[Funding information](https://storm-harbor.github.io/storm-harbor-control-plane/community/sponsorship/) · [CNCF readiness](https://storm-harbor.github.io/storm-harbor-control-plane/community/cncf-readiness/)

Open source under the [Apache License 2.0](https://github.com/Storm-Harbor/.github/blob/master/LICENSE).
