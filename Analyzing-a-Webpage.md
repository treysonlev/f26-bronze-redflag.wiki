**Author(s):** Ayden Garcia, James Moore

# Analyzing a Webpage

RedFlag uses text from the current webpage for its analysis. The extension popup shows the number of flags found and any error. The [[Results Panel]] shows the status while analysis is in progress. If the analysis fails, the popup and the panel show an error.

See [[Checking a Webpage]] for the related user task.

## What happens

1. RedFlag collects the text on the page.
2. It sends the text to the backend, one passage at a time.
3. The backend and AI service determine whether each passage has a claim to flag.
4. RedFlag underlines the flagged text and adds it to the results.

![The results panel showing "Sending page text for analysis..."](placeholder.png)

When the analysis finishes, the panel shows "Analysis complete" and the number of passages checked.

![The results panel showing "Analysis complete"](placeholder.png)

## What RedFlag checks
- Text in the main part of the page (the article).
- Up to 50 passages per scan.
- Passages between 12 and 1,000 characters long.

## What RedFlag skips
- Menus, headers, footers, side columns, forms, dates, bylines, and share buttons.
- Hidden text, and text you type into boxes.
- Code blocks.

RedFlag scans on its own when a page loads and again when the page changes, for example when new posters appear. To scan again manually, see [[Scanning a Page Again]].