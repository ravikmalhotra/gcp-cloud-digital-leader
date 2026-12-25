# Lab 01 · Explore Google Cloud without deploying billable resources

**Duration:** 20 minutes · **Objective:** Recognize projects, regions, zones and cloud CLI access.

## Presenter layout

- Opening: full-screen instructor for 30–60 seconds.
- Demonstration: approximately 75% screen, 25% instructor camera.
- Zoom the browser to make Console controls readable; avoid exposing account IDs or billing information.

## Prerequisites

- Google Cloud account with access to a project.
- Google Cloud Console and Cloud Shell access.
- Permissions to list Compute Engine regions and zones; the Compute Engine API may need enabling.

## Steps

1. Open the Google Cloud Console and identify the project selector.
2. Launch Cloud Shell.
3. Run the following read-only commands:

```bash
gcloud config list
gcloud compute regions list
gcloud compute zones list
gcloud compute zones list --filter='name~^asia-south1-'
```

4. Locate Mumbai (`asia-south1`) and compare with Delhi (`asia-south2`).
5. Explain the relationship between region and zone IDs.
6. Close Cloud Shell without creating any resources.

## Expected results

- CLI configuration shows the active account/project context.
- Region and zone commands list available deployment locations, subject to permissions and API availability.
- No VM or other chargeable workload is created.

## Troubleshooting

- **API not enabled:** Ask an authorized project administrator before enabling it.
- **Permission denied:** Confirm the signed-in identity and minimum required permissions.
- **No active project:** Select a project through the Console or `gcloud config set project PROJECT_ID` using your actual project ID.

## Reflection questions

1. Why are region names not interchangeable with zone names?
2. Would a single VM survive every zone failure?
3. What else must be designed for multi-zone availability?

## Recording checklist

- Hide sensitive IDs and account details.
- Explain each command before execution.
- Pause on output and highlight relevant columns.
- Show expected result and common error states.
- Summarize key takeaways with the camera full-screen.
