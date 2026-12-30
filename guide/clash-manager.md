[All tools](README.md) · [QA](README.md#qa) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.9/Guide.html)

# ![](icons/ClashManager.png) Clash Manager

Locate reported clashes in 3D and track review decisions.

**GSI → QA → Coordination → Clash Manager**

Hold **Shift** and click the command to read these steps in Revit without starting it.

[Watch the short video](video/clash-manager.mp4) · Recorded with an earlier English interface.

## Before you start

Load the models named in the report. For CSV or XLSX, use the column names in the guide’s file formats section. For Navisworks HTML, export both sides with element IDs and model paths.

## Steps

1. Choose **Open Report…** for CSV or XLSX. Use **HTML Folder…** for a Navisworks report folder. Select the test and one clash with two known elements.
2. Choose **Create 3D view** and inspect both objects. Check the source models and IDs. Use **Next clash** to advance. Creating a review view can add a view to the project.
3. Use **Save my comment…** to record your decision. Mark **Resolved** only after verification. **Hide resolved** filters the list. Use **Journal…**, **Drafts…** and **Refresh** to review changes, then **Export…** for a handoff.

## Example

| Import | Review | Comment | Verify |
| --- | --- | --- | --- |
| Clashes.xlsx | Clash 07 | Check clearance | Journal |

## Check your result

Reopen the clash and check that your comment is present.

## What to watch for

If one side is missing, verify model names and numeric IDs. Journals are personal by default. Resolving an entry does not move geometry or rerun clash detection.

---

[← All tools](README.md) · [Files and settings →](reference.md)
