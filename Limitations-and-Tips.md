**Author(s):** Cameron Zell

# Limitations and Tips

RedFlag is a demo prototype. It helps you spot claims to check. It does not decide what is true, and the program may be wrong.

## Not available in this version

- Confidence scores and correctness scores.
- Source credibility ratings.
- Turning RedFlag off for one website only. The switch is for all sites.
- Chat help inside RedFlag.
- Reporting an incorrect flag.
- Checking text inside images.
- Browsers other than Chromium-based browsers.
- Sources from different viewpoints in BiasStar.

## What RedFlag checks

- Up to 50 passages per page, taken from the main article area. On long pages, later text may not be checked.
- Passages between 12 and 1,000 characters long.
- It skips menus, headers, footers, forms, dates, bylines, and hidden text.

## Good to know

- **The backend must be running.** RedFlag works only while the backend window from [[Installing RedFlag]] is open.
- **Only the first flag in a passage is underlined.** The rest show in the [[Results Panel]].
- **Repeat checks may use saved results.** With the database running, text RedFlag has seen before may get its saved result.
- **Results can change.** The AI may give different explanations and evaluations for similar text.
- **Reload tabs after installing.** Tabs open before you installed RedFlag will show "Page not supported".

## Problems and fixes

| What you see | What to do |
|---|---|
| Popup says "Page not supported" | Open a normal webpage. Browser pages such as `chrome://extensions` cannot be scanned. Reload tabs that were open before you installed RedFlag. |
| "Analysis failed: Failed to fetch" | The backend is not running. Start it, then click **Scan this page now**. See [[Installing RedFlag]]. |
| "Analysis failed: Analysis endpoint returned HTTP 502" | The AI service did not answer. Check the backend window for an error, check your `.env` settings, then scan again. |
| Popup says "Unable to scan this page" | Check that the backend is running, then try again. |
| Popup says "No flags found" right after you turned Protection on | Close and reopen the popup. |
| Protection is off but another tab still shows underlines | Reload that tab. Switching Protection changes only the current tab right away. |
| A scan stopped partway | A failed request stops the rest of the scan. Underlines found before the failure stay. Fix the problem, then click **Scan this page now**. |
| Scanning again gives the same result | Unchanged text reuses its earlier result. Reload the page to check it again. |
| Nothing happens on a saved `.html` file | Turn on **Allow access to file URLs** on the extension's Details page. |
