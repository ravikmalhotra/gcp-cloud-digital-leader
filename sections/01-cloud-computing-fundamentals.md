# Section 01 · Cloud Computing Fundamentals

**GCP Cloud Digital Leader | Visual textbook + instructor-ready course**

![Global cloud infrastructure](../images/global-cloud.png)

> [!IMPORTANT]
> This is the **deep-learning edition**. The companion Marp file provides large-font slides for video teaching. GitHub Markdown itself cannot enforce presentation font sizes.

## Learning outcomes

- Explain what makes cloud computing different from remote hosting.
- Compare service and deployment models using business examples.
- Explain scalability, elasticity, availability and resilience.
- Recognize cloud security and cost responsibilities.
- Map cloud decisions to Google Cloud product categories.

## Teaching flow

**Suggested delivery:** 90–120 minutes of concepts plus a 20-minute read-only lab. Use the companion presentation for on-camera teaching and this file for detailed student reading.

---

## 01. What is cloud computing?

### The central idea

Cloud computing is on-demand access to computing capabilities such as processing, storage, databases, networking and managed software through a provider. The defining idea is not simply that servers are somewhere else. It is that capacity is provisioned through APIs, metered, managed and adjusted to business needs.

### Remember these points

- Start with the business requirement, not a product name.
- Distinguish what the cloud provider manages from what the customer controls.
- Evaluate security, reliability, performance and cost together.

### Real-world example

A retailer can add compute capacity during a festival sale and reduce it afterward instead of buying servers for the annual peak.

### Instructor prompt

Ask students: *What changes if the application grows tenfold, a zone becomes unavailable, or the data must remain in one jurisdiction?*

---

## 02. Five essential cloud characteristics

### The central idea

On-demand self-service, broad network access, resource pooling, rapid elasticity and measured service are useful characteristics for recognizing cloud offerings. They explain why cloud changes operating models, not merely equipment ownership.

### Remember these points

- Start with the business requirement, not a product name.
- Distinguish what the cloud provider manages from what the customer controls.
- Evaluate security, reliability, performance and cost together.

### Real-world example

A development team can provision a test environment in minutes and shut it down when testing finishes.

### Instructor prompt

Ask students: *What changes if the application grows tenfold, a zone becomes unavailable, or the data must remain in one jurisdiction?*

---

## 03. Traditional IT versus cloud

### The central idea

Traditional on-premises infrastructure often requires capital procurement, rack space, power, hardware maintenance and capacity planning. Public cloud shifts many infrastructure tasks to the provider, but customers still own architecture, configuration, identity, data and cost governance.

### Remember these points

- Start with the business requirement, not a product name.
- Distinguish what the cloud provider manages from what the customer controls.
- Evaluate security, reliability, performance and cost together.

### Real-world example

Compare a fixed 100-server data center with a service that scales from 10 to 100 application instances when traffic changes.

### Instructor prompt

Ask students: *What changes if the application grows tenfold, a zone becomes unavailable, or the data must remain in one jurisdiction?*

---

## 04. CapEx, OpEx and TCO

### The central idea

Capital expenditure buys long-lived assets. Operating expenditure covers ongoing services and usage. Cloud often shifts cost patterns toward OpEx, but total cost of ownership includes migration, networking, licensing, people, support, resilience and governance. Pay-as-you-go is not synonymous with cheaper.

### Remember these points

- Start with the business requirement, not a product name.
- Distinguish what the cloud provider manages from what the customer controls.
- Evaluate security, reliability, performance and cost together.

### Real-world example

A low-utilization VM left running all month can cost more than a properly sized on-premises alternative.

### Instructor prompt

Ask students: *What changes if the application grows tenfold, a zone becomes unavailable, or the data must remain in one jurisdiction?*

---

## 05. Scalability versus elasticity

### The central idea

Scalability is the ability to support more load by adding resources. Elasticity is the ability to expand and contract capacity with demand. Vertical scaling changes the size of a resource; horizontal scaling changes the number of instances.

### Remember these points

- Start with the business requirement, not a product name.
- Distinguish what the cloud provider manages from what the customer controls.
- Evaluate security, reliability, performance and cost together.

### Real-world example

An online shop adds more application instances during peak traffic and removes them overnight.

### Instructor prompt

Ask students: *What changes if the application grows tenfold, a zone becomes unavailable, or the data must remain in one jurisdiction?*

---

## 06. Availability, reliability and resilience

### The central idea

Availability describes whether a service is accessible. Reliability describes consistent correct operation over time. Resilience is the ability to withstand and recover from failures. Multiple zones can reduce zonal risk, while a regional disaster recovery design addresses a different failure scope.

### Remember these points

- Start with the business requirement, not a product name.
- Distinguish what the cloud provider manages from what the customer controls.
- Evaluate security, reliability, performance and cost together.

### Real-world example

Three application instances in separate zones still depend on the database being resilient.

### Instructor prompt

Ask students: *What changes if the application grows tenfold, a zone becomes unavailable, or the data must remain in one jurisdiction?*

---

## 07. IaaS, PaaS and SaaS

### The central idea

IaaS exposes infrastructure primitives such as VMs and networking. PaaS abstracts more of the application platform and runtime. SaaS delivers a finished application. The customer-provider responsibility boundary changes across these models.

### Remember these points

- Start with the business requirement, not a product name.
- Distinguish what the cloud provider manages from what the customer controls.
- Evaluate security, reliability, performance and cost together.

### Real-world example

Compute Engine is IaaS-oriented; Cloud Run is a managed application runtime; Google Workspace is SaaS.

### Instructor prompt

Ask students: *What changes if the application grows tenfold, a zone becomes unavailable, or the data must remain in one jurisdiction?*

---

## 08. Public, private, hybrid and multicloud

### The central idea

Public cloud provides shared provider infrastructure with logical isolation. Private cloud is dedicated to one organization. Hybrid connects private/on-premises environments with public cloud. Multicloud uses more than one cloud provider. Hybrid and multicloud solve different problems and can coexist.

### Remember these points

- Start with the business requirement, not a product name.
- Distinguish what the cloud provider manages from what the customer controls.
- Evaluate security, reliability, performance and cost together.

### Real-world example

A bank retains a legacy system on-premises while connecting it to Google Cloud analytics; a separate workload also uses another provider.

### Instructor prompt

Ask students: *What changes if the application grows tenfold, a zone becomes unavailable, or the data must remain in one jurisdiction?*

---

## 09. Virtualization, containers and serverless

### The central idea

Virtual machines virtualize hardware with guest operating systems. Containers package application code and dependencies while sharing a host kernel. Serverless products abstract much of server provisioning and scaling, but still run on servers and retain operational responsibilities.

### Remember these points

- Start with the business requirement, not a product name.
- Distinguish what the cloud provider manages from what the customer controls.
- Evaluate security, reliability, performance and cost together.

### Real-world example

A legacy application runs on Compute Engine, a microservice runs in GKE, and an event-driven container runs on Cloud Run.

### Instructor prompt

Ask students: *What changes if the application grows tenfold, a zone becomes unavailable, or the data must remain in one jurisdiction?*

---

## 10. Cloud networking foundations

### The central idea

IP addresses identify endpoints, DNS resolves names, latency is delay, bandwidth is transfer capacity and throughput is achieved transfer rate. Regions, zones, edge locations and private connections shape user experience and architecture.

### Remember these points

- Start with the business requirement, not a product name.
- Distinguish what the cloud provider manages from what the customer controls.
- Evaluate security, reliability, performance and cost together.

### Real-world example

A video service can use edge caching to reduce repeated long-distance transfers.

### Instructor prompt

Ask students: *What changes if the application grows tenfold, a zone becomes unavailable, or the data must remain in one jurisdiction?*

---

## 11. Shared responsibility and security

### The central idea

Google secures underlying infrastructure, while customers must configure access, protect data, select appropriate services and meet regulatory requirements. Exact responsibilities depend on the product and service model. Least privilege, MFA, encryption and logging are foundational.

### Remember these points

- Start with the business requirement, not a product name.
- Distinguish what the cloud provider manages from what the customer controls.
- Evaluate security, reliability, performance and cost together.

### Real-world example

A public storage bucket caused by an incorrect access policy is a customer configuration risk.

### Instructor prompt

Ask students: *What changes if the application grows tenfold, a zone becomes unavailable, or the data must remain in one jurisdiction?*

---

## 12. Migration and transformation

### The central idea

Rehost, replatform, refactor, retain and retire represent different migration strategies. Transformation also involves operating processes, data, people and measurable business outcomes. Migrating a VM without changing its architecture is not the same as modernizing the application.

### Remember these points

- Start with the business requirement, not a product name.
- Distinguish what the cloud provider manages from what the customer controls.
- Evaluate security, reliability, performance and cost together.

### Real-world example

A company initially rehosts a legacy service, then refactors a high-demand component to Cloud Run.

### Instructor prompt

Ask students: *What changes if the application grows tenfold, a zone becomes unavailable, or the data must remain in one jurisdiction?*

---

## 13. Business outcomes and trade-offs

### The central idea

Evaluate agility, time to market, global reach, innovation, resilience and data-driven decisions against risks such as lock-in, skills gaps, governance complexity, variable cost and network dependency. A good cloud decision begins with business requirements.

### Remember these points

- Start with the business requirement, not a product name.
- Distinguish what the cloud provider manages from what the customer controls.
- Evaluate security, reliability, performance and cost together.

### Real-world example

A healthcare analytics project prioritizes residency, privacy and reliability before selecting compute products.

### Instructor prompt

Ask students: *What changes if the application grows tenfold, a zone becomes unavailable, or the data must remain in one jurisdiction?*

---

## Cloud service model comparison

| Model | Customer primarily manages | Provider primarily manages | Example |
|---|---|---|---|
| IaaS | OS, application, data, access configuration | Physical infrastructure and virtualization | Compute Engine |
| Managed application platform | Application, data, application configuration | More runtime and infrastructure operations | Cloud Run |
| SaaS | Users, data use, configuration | Application and underlying stack | Google Workspace |

## Deployment model comparison

| Model | Best suited to | Key trade-off |
|---|---|
| Public | Fast provisioning, global services | Governance and consumption management |
| Private | Dedicated control requirements | Operational effort and capacity planning |
| Hybrid | Existing systems and staged migration | Integration and identity complexity |
| Multicloud | Provider diversity and specific capabilities | Operational and architectural complexity |

![Cloud infrastructure illustration](../images/cloud-data-centers.png)

## Knowledge checks

1. Why is cloud elasticity different from scalability?
2. What is the customer responsible for when using a managed runtime?
3. Why does pay-as-you-go not guarantee lower TCO?
4. When would hybrid cloud be preferable to an immediate full migration?
5. What is the difference between a zone outage and a region outage?

### Suggested answers

1. Elasticity includes contracting as well as expanding capacity to match demand.
2. Application code, data, permissions, configuration and appropriate security controls remain customer concerns.
3. Unused resources, data transfer, licenses and operational costs still matter.
4. Regulatory, latency, dependency or migration constraints may require a staged approach.
5. A zone is one failure domain within a region; region loss requires a separate recovery strategy.

## Hands-on practice

Continue to [Lab 01: Cloud Shell and infrastructure exploration](../labs/01-cloud-fundamentals-exploration.md).

## Official references

- [Cloud Digital Leader certification](https://cloud.google.com/learn/certification/cloud-digital-leader)
- [Cloud Digital Leader exam guide](https://cloud.google.com/learn/certification/guides/cloud-digital-leader)
- [Google Cloud documentation](https://docs.cloud.google.com/docs/overview)

**Visual in this file was generated with Microsoft Copilot.**