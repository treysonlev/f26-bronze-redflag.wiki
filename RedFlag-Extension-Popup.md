
# Interface – RedFlag Extension Popup

**Author:** Ayden Garcia, James Moore

## Overview

The RedFlag Extension Popup is the primary interface for checking the status of RedFlag and controlling its operation.

Users can open the popup to determine whether RedFlag is enabled, check the results of a webpage analysis, or manually request another scan.

The popup is accessible through the RedFlag extension icon in the browser toolbar.

## Opening the Extension Popup

To access the interface:

1. Open Google Chrome.
2. Navigate to a webpage.
3. Locate the RedFlag extension icon in the browser toolbar.
4. Click the icon to open the popup.
5. Review the information displayed.

**Screenshot 1: Insert an image of the RedFlag extension popup with its main controls visible.**

## Interface Components

### 1. Header

The top section of the popup displays the name "RedFlag" along with the description "Misinformation alert demo."

This identifies the extension and its purpose.

### 2. Protection Switch

The protection switch allows users to enable or disable RedFlag.

The switch uses two visual states:

- **Red:** RedFlag protection is enabled.
- **Gray:** RedFlag protection is disabled.

To change the protection setting, click the switch.

**Screenshot 2: Insert images showing RedFlag protection enabled and disabled.**

### 3. Analysis Status Box

The status box displays information about the current webpage's analysis.

It contains a number or symbol, a status title, and a short message explaining the result.

Possible status messages include:

- **Flags found:** One or more claims may need verification.
- **No flags found:** The analysis did not identify any claims to flag.
- **Analysis failed:** RedFlag could not complete the analysis.

Users should check the status box to determine whether further action is needed.

**Screenshot 3: Insert an image of the popup displaying a completed analysis with flagged claims.**

### 4. Scan This Page Now Button

The **Scan this page now** button allows users to manually request another analysis of the current webpage.

To use this feature:

1. Open the RedFlag extension popup.
2. Locate the Scan this page now button.
3. Click the button.
4. Review the analysis results after the scan finishes.

This feature is useful when webpage content changes or the previous analysis encounters an error.

**Screenshot 4: Insert an image showing the Scan this page now button.**

### 5. Informational Notice

The popup includes the following notice:

"Demo screening only. Review sources before deciding whether a claim is true or false."

This reminds users that RedFlag is designed to assist with identifying potential misinformation rather than provide definitive judgments.

## Using the Popup to Review Results

After a webpage has been analyzed:

1. Open the RedFlag popup.
2. Review the number of flags found.
3. Return to the webpage and locate any underlined claims.
4. Click an underlined claim or the red RedFlag button to open the Results Panel.
5. Review the claim, explanation, and available sources.

## Troubleshooting

### No Flags Found

If no claims are flagged, RedFlag did not identify any claims requiring verification during the scan.

This does not guarantee that all information on the webpage is accurate.

### Analysis Failed

If the analysis fails, verify that the RedFlag backend is running and that the extension is enabled.

You can use the Scan this page now button to attempt another scan.

### Protection Disabled

If RedFlag is disabled, open the popup and use the protection switch to enable it.

## Related Tasks

- [[Checking a Webpage]]
- [[Reviewing Analysis Results]]
- [[Turning RedFlag On or Off]]
- [[Scanning a Page Again]]
- [[Results Panel]]
