# Troubleshooting

## I can sign in, but there are no devices

Open **Devices** and check the selection. If the list is empty, have an administrator verify the Traccar connection under **Settings → General**, including API Base URL, credentials, and Device Source. Check the application's status message for connection errors.

Traccar Scope API login and the Traccar connection are separate, so a successful sign-in does not prove the tracker service is reachable.

## Older trips are missing from History

Expand the appropriate year and month. Use the History refresh button. Confirm that the intended devices are selected and that your account can access the corresponding vehicles. If history is still absent, have an administrator check stored data and device assignments.

## A panel is misplaced

Choose **Reset windows to original positions** from the map toolbar. Panels can be dragged by their headings, and some have a separate height resize handle.

## A graph is empty

Check a numeric **Data element**. The initial graph may be empty until a field is selected. Confirm that the selected trip or days contain that field. Fields listed as ignored are not drawn.

If closing and reopening the same trip graph appears to do nothing, try another trip's graph, then return to the original trip. This behavior was observed during the documentation walkthrough and needs further application testing.

## A telemetry value looks wrong

Check the point timestamp, field units, and assigned Device Protocol Profile. Verify the source key and conversion using a known sample. A graph can scale several fields together; review its normalization setting and field legend instead of interpreting every line directly from the vertical axis.

## Vehicle status looks old or incomplete

Read the point age and timestamp. Historical selections can show historical values. Some attributes are not present in every point, and available fields vary by tracker. Review **Other fields** and the status-card preferences inside **Settings → Vehicle Catalog**.

## A report is empty or differs from a day summary

Verify Vehicle, From, Through, Tag, and report type, then choose **Run report**. Reports use the authorized saved-trip context; a loaded history summary and selected-trip detected events may not yet show identical counts. Refresh and compare the same time range and vehicle before treating a difference as missing data.

## An import reports an assignment conflict

Review **Current Device Assignments** inside Vehicle Catalog and their effective dates. Avoid changing historical boundaries solely to bypass a conflict. Preserve the original file and status message for investigation.

## Settings differ from a screenshot

Your account permissions, deployed version, tracker protocol, and installation settings can change the available controls. The screenshots were captured from the working app on October 13, 2026; they intentionally omit identifying details and map locations.
