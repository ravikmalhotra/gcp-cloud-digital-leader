---
marp: true
theme: ravi-gcp
paginate: true
size: 16:9
---


<!-- COURSE-PRESENTATION-BRAND -->
**GCP - Cloud Digital Leader by Ravi K Malhotra**

<!-- _class: lead -->
# 01. Cloud Computing Fundamentals

**GCP - Cloud Digital Leader by Ravi K Malhotra | Visual lecture**

![width:700](../images/global-infrastructure.png)

---

# Cloud computing and the NIST characteristics

**Concept**

Cloud computing and the NIST characteristics is a core decision area within Cloud Computing Fundamentals. Start with the business requirement, identify the relevant Google Cloud capabilities, and distinguish customer configuration from provider-managed components.

---

# Cloud computing and the NIST characteristics: architecture and example

![width:740](../images/global-infrastructure.png)

---

# Cloud computing and the NIST characteristics: apply it

**Business scenario**

An enterprise team evaluates cloud computing and the nist characteristics for a new customer-facing application, documenting expected business value and operational constraints.

**Design checkpoint**

Validate security, availability, performance, cost, and governance before selecting the solution.

---

# Virtualization and abstraction

**Concept**

Virtualization and abstraction is a core decision area within Cloud Computing Fundamentals. Start with the business requirement, identify the relevant Google Cloud capabilities, and distinguish customer configuration from provider-managed components.

---

# Virtualization and abstraction: architecture and example

![width:740](../images/global-infrastructure.png)

---

# Virtualization and abstraction: apply it

**Business scenario**

An enterprise team evaluates virtualization and abstraction for a new customer-facing application, documenting expected business value and operational constraints.

**Design checkpoint**

Validate security, availability, performance, cost, and governance before selecting the solution.

---

# Public cloud

**Concept**

Provider-owned shared infrastructure serves multiple tenants with logical isolation. Customers provision services on demand and pay according to pricing and usage.

---

# Public cloud: architecture and example

![width:740](../images/deployment-models.png)

---

# Public cloud: apply it

**Business scenario**

An online retailer scales web capacity on Google Cloud during a seasonal sale.

**Design checkpoint**

Assess data residency, access boundaries, service quotas, cost, and the shared-responsibility boundary.

---

# Private cloud

**Concept**

Cloud-style automation and self-service are dedicated to one organization, hosted on premises or by a provider. Private does not automatically mean more secure.

---

# Private cloud: architecture and example

![width:740](../images/deployment-models.png)

---

# Private cloud: apply it

**Business scenario**

A regulated organization runs dedicated virtualized workloads while retaining its own infrastructure team.

**Design checkpoint**

Consider capital expense, operational burden, elasticity limits, and governance.

---

# Hybrid cloud

**Concept**

Hybrid cloud integrates private or on-premises infrastructure with public cloud for a connected operating model. Connectivity, identity, and data movement are key design concerns.

---

# Hybrid cloud: architecture and example

![width:740](../images/deployment-models.png)

---

# Hybrid cloud: apply it

**Business scenario**

A bank keeps a core system on premises and sends approved datasets to BigQuery for analytics.

**Design checkpoint**

Design identity federation, private connectivity, latency budgets, and failure handling.

---

# Multicloud

**Concept**

Multicloud uses services from more than one cloud provider. It can coexist with hybrid cloud, but adds operational complexity.

---

# Multicloud: architecture and example

![width:740](../images/deployment-models.png)

---

# Multicloud: apply it

**Business scenario**

A company runs analytics on Google Cloud and separate workloads on another cloud.

**Design checkpoint**

Weigh portability against cross-cloud networking, egress cost, duplicated skills, and policy drift.

---

# Infrastructure as a Service (IaaS)

**Concept**

IaaS supplies virtualized compute, networking, and storage. The customer generally manages guest OS, middleware, applications, and data.

---

# Infrastructure as a Service (IaaS): architecture and example

![width:740](../images/service-models.png)

---

# Infrastructure as a Service (IaaS): apply it

**Business scenario**

Compute Engine virtual machines support a legacy application requiring operating-system control.

**Design checkpoint**

Check OS patching, instance hardening, backups, scaling, and total cost.

---

# Platform as a Service (PaaS)

**Concept**

PaaS provides a managed application platform so teams focus on code and data while the provider operates more of the runtime and infrastructure.

---

# Platform as a Service (PaaS): architecture and example

![width:740](../images/service-models.png)

---

# Platform as a Service (PaaS): apply it

**Business scenario**

A development team deploys an application to a managed runtime rather than maintaining VMs.

**Design checkpoint**

Confirm runtime constraints, portability, scaling model, and responsibility boundaries.

---

# Software as a Service (SaaS)

**Concept**

SaaS delivers a complete application to users. The provider operates the application stack while customers manage accounts, data, configuration, and usage.

---

# Software as a Service (SaaS): architecture and example

![width:740](../images/service-models.png)

---

# Software as a Service (SaaS): apply it

**Business scenario**

A company adopts Google Workspace for collaboration.

**Design checkpoint**

Review identity, data retention, vendor terms, integration, and user lifecycle.

---

# CapEx versus OpEx

**Concept**

CapEx versus OpEx is a core decision area within Cloud Computing Fundamentals. Start with the business requirement, identify the relevant Google Cloud capabilities, and distinguish customer configuration from provider-managed components.

---

# CapEx versus OpEx: architecture and example

![width:740](../images/global-infrastructure.png)

---

# CapEx versus OpEx: apply it

**Business scenario**

An enterprise team evaluates capex versus opex for a new customer-facing application, documenting expected business value and operational constraints.

**Design checkpoint**

Validate security, availability, performance, cost, and governance before selecting the solution.

---

# Shared responsibility and cloud economics

**Concept**

Cloud providers secure the underlying service infrastructure; customers remain accountable for their data, identities, configurations, and workload-specific controls. Exact responsibilities vary by service.

---

# Shared responsibility and cloud economics: architecture and example

![width:740](../images/global-infrastructure.png)

---

# Shared responsibility and cloud economics: apply it

**Business scenario**

Compare customer patching duties for Compute Engine with managed Cloud Run.

**Design checkpoint**

Document control owners and verify IAM, encryption, monitoring, and compliance.

---

# Key takeaways

- Start with business needs, then select cloud capabilities.
- Know the responsibility boundary and deployment scope.
- Check security, availability, latency, cost, and operations.

**Next:** Review the lesson and complete the linked labs.
