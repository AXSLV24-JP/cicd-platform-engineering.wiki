# Andres San Lucas — Infrastructure Engineering Portfolio

**Data Center Networking · Cloud & GPU Infrastructure · DevOps · AI Automation · Security**

Japan-based network and cloud infrastructure engineer with over 15 years of experience across on-premises and cloud environments. I bridge physical infrastructure, enterprise networking, cloud platforms, production automation and AI/ML infrastructure. My work emphasizes repeatable deployments, secure connectivity, operational resilience and practical troubleshooting.

This portfolio summarizes professional experience and technical capabilities. Employer and customer identities, internal network designs, credentials, production endpoints and proprietary implementation details are intentionally omitted.

## Contents

- [Cloud and network infrastructure](#cloud-and-network-infrastructure)
- [Infrastructure as code and delivery](#infrastructure-as-code-and-delivery)
- [CI/CD engineering case study](#cicd-engineering-case-study)
- [GPU infrastructure and AI engineering](#gpu-infrastructure-and-ai-engineering)
- [Security and operational reliability](#security-and-operational-reliability)
- [Video systems and product ownership](#video-systems-and-product-ownership)
- [Data center engineering](#data-center-engineering)
- [Enterprise IT and earlier experience](#enterprise-it-and-earlier-experience)
- [Technical skill set](#technical-skill-set)
- [Certifications and training](#certifications-and-training)
- [Education](#education)

## Cloud and network infrastructure

Since 2023, I have worked as a cloud infrastructure and network engineer at a large enterprise, co-owning infrastructure across development, staging and production environments for a distributed video platform. My responsibilities span networking, compute, Kubernetes, service integration and operational support.

- Configure AWS VPCs, private subnets, security groups, route tables and private connectivity.
- Maintain cross-account AWS PrivateLink connectivity and contribute to Transit Gateway routing between cloud and on-premises networks.
- Manage DNS records and repeatable cloud configurations through Route 53 and Terraform.
- Manage Kubernetes capacity, platform upgrades and application deployment workflows.
- Support Windows and Linux infrastructure, distributed services and production incident investigation.

## Infrastructure as code and delivery

I co-own a Terraform repository and Git-based delivery workflows, helping teams replace manual infrastructure changes with reviewable and repeatable deployment patterns.

- Develop reusable Terraform modules with consistent interfaces for multiple environments.
- Use GitHub, GitHub Actions, Bazel, Helm and ArgoCD to support build and GitOps delivery workflows.
- Create operational scripts and automation using Python, Go, PowerShell and Bash; integrate AWS CLI, kubectl and application APIs.
- Support engineering team onboarding with documented module interfaces and infrastructure patterns.
- Review changes, investigate failed deployments and coordinate safe promotion between environments.

## CI/CD engineering case study

In my independent engineering projects, I have developed and documented a delivery approach focused on runner isolation, cost control, reproducible artifacts and controlled release promotion. The following is a sanitized architectural overview; no private source code, infrastructure identifiers or deployment credentials are included.

```mermaid
flowchart TD
    A[GitHub pull request] --> B[Isolated Ubuntu CI runner]
    B --> C[Secret scanning and automated tests]
    C --> D[Review and merge]
    D --> E[Build release candidate once]
    E --> F[Integration verification]
    F --> G[Publish image to container registry]
    G --> H[Manual production promotion by digest]
    H --> I[Production verification]
    I --> J[Rollback if required]

    classDef source fill:#dbeafe,stroke:#2563eb,color:#172554,stroke-width:2px;
    classDef test fill:#dcfce7,stroke:#16a34a,color:#14532d,stroke-width:2px;
    classDef artifact fill:#ede9fe,stroke:#7c3aed,color:#3b0764,stroke-width:2px;
    classDef approval fill:#fef3c7,stroke:#d97706,color:#78350f,stroke-width:2px;
    classDef rollback fill:#ffe4e6,stroke:#e11d48,color:#881337,stroke-width:2px;
    class A,B source;
    class C,F,I test;
    class E,G artifact;
    class D,H approval;
    class J rollback;
```

- Use disposable virtual machines for CI jobs on a self-hosted Ubuntu machine.
- Validate changes with automated tests, security checks and infrastructure synthesis before candidate release.
- Build container images once, test those artifacts and record their immutable digests for subsequent promotion.
- Separate candidate publishing permissions from production deployment permissions and use short-lived identity federation instead of stored cloud access keys.
- Require deliberate production promotion rather than automatic deployment on merge.
- Retain previous artifact digests for rollback and verify production-specific integrations separately.

This approach demonstrates CI/CD platform engineering and release governance. It does not imply that every production integration has been independently validated, nor does it claim measured savings or availability outcomes without supporting evidence.

## GPU infrastructure and AI engineering

My AI infrastructure experience focuses on the compute, networking and operational foundations that support model training and inference, rather than claiming ownership of the underlying research models.

- Provision and operate cloud GPU infrastructure for PyTorch and vLLM-based training and inference workloads.
- Support physical GPU server infrastructure and hardware operations in data centers.
- Support model deployment and integration using Amazon Bedrock.
- Assist with annotation tooling, dataset workflows and computer vision platform integration.
- Apply camera calibration techniques to support computer vision inference accuracy.
- Use AI-assisted tooling to develop and improve infrastructure and operational automation scripts.

## Security and operational reliability

Security and reliability are integral to infrastructure design and production operations.

- Support vulnerability scanning, penetration testing, periodic security reviews and patch coordination.
- Build PKI and certificate lifecycle workflows for service-to-service mutual TLS (mTLS).
- Apply network segmentation, least-privilege access and firewall controls.
- Work with enterprise identity and access technologies such as Active Directory, Entra ID and Azure PIM.
- Use Prometheus and Grafana for monitoring and observability, and participate in on-call production support.
- Collaborate with engineering teams on integration reviews, operational risks and troubleshooting.

## Video systems and product ownership

My experience includes engineering a large distributed IP video management platform and contributing to product ownership for an enterprise camera fleet.

- Support recording, streaming, failover, storage and metadata services across distributed video management infrastructure.
- Conduct proof-of-concept tests for recording performance, RTSP throughput, bandwidth and latency to inform architecture decisions.
- Collaborate on real-time multi-feed visualization for operational situational awareness.
- Coordinate camera requirements, vendor/model selection, rollout priorities and integration requirements across teams.
- Work with Bosch and Axis IP cameras, RTSP and camera calibration workflows.

## Data center engineering

I have hands-on experience with data center networking and field engineering across Japan and earlier fiber networking experience in Ecuador. I have worked with enterprise infrastructure teams and technology partners to support installations, migrations, maintenance and troubleshooting.

### Physical infrastructure

- Server and network equipment installation, rack-and-stack, labeling and cable management.
- Fiber optic and Ethernet installation, testing, cleaning and replacement.
- Hardware fault isolation and component replacement, including server memory, motherboards and GPU-related work.
- Smart-hands support, server room maintenance, tape management and circuit migration assistance.
- Low-voltage AC/DC power systems and planned or predictive maintenance.

### Network engineering and testing

- Routing and switching with BGP, OSPF, Cisco IOS, Juniper, Arista, Dell EMC and HPE Aruba equipment.
- LAN/WAN and SD-WAN implementation, VLANs, network segmentation and connectivity validation.
- Fiber testing and fault isolation using OTDR, LSPM, VFL, BER, OSA and MPO test tools.
- WLAN site surveys using Ekahau, wireless coverage evaluation and network installation.
- Firewall and network appliance experience, including Palo Alto and Riverbed.

### Operations and regional support

- On-site infrastructure support at multiple data centers and enterprise sites across Japan, including Osaka, Kyoto and Chiba.
- Storage and backup hardware support, including Quantum systems.
- Earlier experience implementing fiber networking at an internet service provider's data center in Ecuador and troubleshooting routing and switching equipment.

## Enterprise IT and earlier experience

Before focusing on cloud platform engineering, I supported regional enterprise IT and network operations, data center infrastructure and web development.

- Regional IT operations, network implementation, hardware support and end-user services.
- Windows and Linux administration, VMware, operating system migration, fleet reimaging and enterprise device management.
- Active Directory, SCCM, BitLocker, ServiceNow workflows and IT asset management.
- Web development and hosting with CMS platforms including Magento, WordPress and Drupal.
- Integration of payment APIs including PayPal, Square and Stripe, plus AWS-based web hosting.

## Technical skill set

| Area | Technologies and capabilities |
| --- | --- |
| Cloud | AWS EC2, VPC, PrivateLink, Transit Gateway, Route 53, GPU compute, Bedrock; Azure |
| Containers and platforms | Kubernetes, Docker, Helm, VMware, Linux/UNIX, Windows |
| IaC and delivery | Terraform, GitHub Actions, ArgoCD, Bazel, Git, AWS CLI, kubectl |
| Programming and automation | Python, Go, PowerShell, Bash, SQL; earlier web development experience |
| AI infrastructure | GPU provisioning, PyTorch, vLLM, Amazon Bedrock, dataset and annotation workflows |
| Observability | Prometheus, Grafana, production on-call support |
| Security | PKI, mTLS, vulnerability scanning, penetration testing, identity and access, firewalls |
| Networking | BGP, OSPF, Cisco IOS, Juniper, Arista, DNS, DHCP, SD-WAN, Ekahau |
| Data center | Fiber optics, Ethernet, OTDR, rack-and-stack, hardware maintenance, storage systems |
| Video infrastructure | IP cameras, RTSP, recording, streaming, failover, storage and calibration |

## Certifications and training

The following credentials and training are listed in my professional CV. Issuer verification and current validity are not represented here.

- AWS Cloud Infrastructure Foundation
- Agentic AI
- CCNA 200-301
- Certified Web Master Programmer in HTML5 and Java
- Quantum ActiveScale P100 and X100 Hardware
- Quantum Scalar i3/i6 Training Assessment
- Ekahau WLAN Survey and ECSE Design
- Dell EMC Server Maintenance

## Education

**Murray State University — Kentucky, United States**  
Bachelor of Science in Computer Science, area in Computer Information Systems (2003–2008).

**Urdesa Computer and Technologies — Guayaquil, Ecuador**  
Website planning and design; JavaScript and Macromedia Flash animation technology (1996).

---

[GitHub profile](https://github.com/AXSLV24-JP) · Based in Japan · Professional interests: AI infrastructure, DevOps, cloud engineering, network engineering, infrastructure automation and security.

## CI/CD permission separation

This conceptual diagram expands the case study above. It illustrates separate publishing and deployment permissions without exposing infrastructure identifiers or private configuration.

```mermaid
flowchart LR
    subgraph Candidate[Candidate publishing]
        A[Build and test once] --> B[Short-lived publishing identity]
        B --> C[Container registry]
    end
    subgraph Release[Controlled production release]
        D[Manual promotion approval] --> E[Short-lived deployment identity]
        E --> F[Deploy verified image by digest]
        F --> G[Production verification]
        G --> H[Restore previous digest if required]
    end
    C -->|Immutable image digest| F

    classDef test fill:#dcfce7,stroke:#16a34a,color:#14532d,stroke-width:2px;
    classDef identity fill:#dbeafe,stroke:#2563eb,color:#172554,stroke-width:2px;
    classDef artifact fill:#ede9fe,stroke:#7c3aed,color:#3b0764,stroke-width:2px;
    classDef approval fill:#fef3c7,stroke:#d97706,color:#78350f,stroke-width:2px;
    classDef rollback fill:#ffe4e6,stroke:#e11d48,color:#881337,stroke-width:2px;
    class A,G test;
    class B,E identity;
    class C,F artifact;
    class D approval;
    class H rollback;
    style Candidate fill:#f5f3ff,stroke:#7c3aed,color:#3b0764
    style Release fill:#eff6ff,stroke:#2563eb,color:#172554
```
