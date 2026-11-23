**Author:** Trey Leverett

# Results Panel

## Overview

The Results Panel is the card list that RedFlag opens on top of the webpage. It shows every claim the analysis flagged, why each one was flagged, and any source links. It also shows the analysis status while a scan is running.

The panel opens when you click an underlined claim or the red **RedFlag** button at the bottom right of the page. It closes when you click the **×** in its header.

## Opening the Panel

1. Open a webpage that RedFlag has analyzed.
2. Do one of the following:
   - Click an underlined claim. The panel opens and scrolls to that claim's card.
   - Click the red **RedFlag** button. The panel opens at the top of the list.

## Interface Components

### 1. Header

The dark header shows the **⚑ RedFlag** title and a **×** button that closes the panel.

### 2. Summary line

Below the header, one line summarizes the scan:

- **"N claims may need verification on this page."** — at least one flag was found.
- **"Analyzing visible page text…"** — a scan is still running.
- **"No claims were flagged by the analysis response."** — the scan finished and found nothing.

### 3. Example analysis request and response

This section shows what RedFlag actually sent to the backend and what came back, which is useful for seeing how the demo works:

- **Text sent to backend** — the passage of page text from the last request.
- **Response received** — the answer from the analysis service. While waiting it shows "Waiting for backend response...".
- A status line at the bottom, such as "Sending page text for analysis…", "Analysis complete (N text passages checked).", or "Analysis failed: [reason]".

### 4. Flag cards

Each flagged claim gets its own card, colored by flag type (red for flags, purple for BiasStar, yellow for Signal Warning). Every card shows:

- **The label** — the flag type or category, such as "Needs verification".
- **The claim** — the flagged text in quotation marks.
- **The explanation** — why the claim was flagged.
- **Source links** — shown only when the backend returned sources for that claim. Links open in a new tab.

If nothing was flagged, this area shows "Results returned by the analysis service appear here."

## Reading the Results

- A flag means the claim should be checked, **not** that it is false.
- Not every flag has source links. When links are present, open them and compare the source with the claim.
- The explanations come from an AI service and can differ between scans of similar text.
