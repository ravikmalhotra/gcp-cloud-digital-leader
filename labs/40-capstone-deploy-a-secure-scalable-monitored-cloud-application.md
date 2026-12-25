# Lab 40: Capstone deploy a secure scalable monitored cloud application

> **Type:** Guided demonstration | **Level:** Foundation to intermediate | **Time:** 30-60 minutes (estimate)

## Objective
Demonstrate capstone deploy a secure scalable monitored cloud application in a controlled Google Cloud project and explain what each configuration accomplishes.

## Prerequisites
- A Google Cloud account with access to a sandbox project.
- Billing enabled only where required; use a budget and alerts before creating billable resources.
- Permissions appropriate to the specific task. Do not grant Owner broadly.
- Cloud Shell or an authenticated Google Cloud CLI session.

## Architecture and visual context
![Cloud infrastructure illustration](../images/global-infrastructure.png)

## Guided procedure
1. Open Google Cloud Console and select a disposable sandbox project. Record the project ID.
2. Open the product area relevant to **Capstone deploy a secure scalable monitored cloud application**. Review region, zone, network, IAM, and cost choices before provisioning.
3. Inspect existing resources and avoid changing production resources.
4. Execute the applicable read-only discovery commands in Cloud Shell (replace placeholders):

```bash
gcloud config list
gcloud projects list
gcloud services list --enabled
```

5. In the Console, follow the service's current guided creation or configuration workflow for **Capstone deploy a secure scalable monitored cloud application**. Select the least-privileged and lowest-cost settings compatible with the exercise.
6. Record screenshots of the configuration, the resulting resource, and any validation output. Never expose credentials, tokens, or sensitive project data.
7. Validate the result against the objective. If a resource was provisioned, test its basic operation and inspect logs or status.

## Expected evidence
- Correct project and product context is visible.
- A configuration or read-only inventory demonstrates the requested concept.
- The learner can explain the security, cost, and resilience implications.

## Troubleshooting
- **Permission denied:** Confirm IAM roles and project selection; do not bypass controls.
- **API disabled:** Enable the relevant API only with authorization.
- **Quota or region limitation:** Check product availability and quotas; select an approved location.
- **Billing blocked:** Use a read-only exploration instead of provisioning.

## Cost and cleanup
Resources such as VMs, databases, load balancers, networking and AI endpoints may incur charges. Stop or delete all temporary resources after documenting results. Check Billing reports for residual usage. Budget alerts do not cap spend.

## Video demonstration outline
1. 60-second objective and architecture introduction.
2. 3-minute concept recap with the corresponding Marp slides.
3. Screen demonstration with approximately 75% screen and 25% camera.
4. Validate, troubleshoot one common error, then clean up.

## Instructor validation note
This is a guided lab blueprint, **not an execution-tested deployment script**. Console labels, permissions, pricing, and product availability can change. Validate the procedure in a disposable project before recording.

## References
- [Google Cloud documentation](https://cloud.google.com/docs)
- [Google Cloud pricing](https://cloud.google.com/pricing)

Visual in this file was generated with Microsoft Copilot.
