[All tools](README.md) · [QA](README.md#qa) · [Field reference](reference.md) · [Offline guide](https://github.com/GSI-BIM/GSI-Revit/releases/download/v0.4.9/Guide.html)

# ![](icons/OpenEnds.png) Open Ends

Find unconnected end connectors on rigid and flexible ducts and pipes.

**GSI → QA → Coordination → Open Ends**

Hold **Shift** and click the command to read these steps in Revit without starting it.

[Watch the short video](video/open-ends.mp4) · Recorded with an earlier English interface.

## Before you start

Select a short run of ducts or pipes first if you want a focused check. The scan excludes fittings.

## Steps

1. Open **Open Ends** and choose the selection or loaded model. Confirm the scope before continuing. A wider search may also show intentionally open branches.
2. Click **Check** and review the results by category or ID. Filter the list to the affected run. Use **Copy ID** if you need an issue list.
3. Select a row and click **Show** to inspect the endpoint. Use **Highlight** for a set of results. Decide whether each open connector is intentional before editing.

## Example

| Run | Scan | Show | Verify |
| --- | --- | --- | --- |
| Supply duct | 1 open end | Free connector | Check again |

## Check your result

After reconnecting an unintended gap in Revit, run **Check** again.

## What to watch for

A free end can be intentional. The scan reports connectivity and leaves the geometry unchanged. Check the adjoining fitting manually if the condition is unclear.

---

[← All tools](README.md) · [Check GSI Fields →](check-gsi-fields.md)
