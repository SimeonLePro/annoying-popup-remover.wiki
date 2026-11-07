
# How It Works

Annoying Pop-up Remover uses JavaScript and CSS to detect and remove unwanted elements from supported websites.

The userscript relies on three main techniques.

## 1. CSS Hiding

CSS is used to hide unwanted elements as early as possible.

This prevents pop-ups, banners and other elements from briefly appearing when a page loads.

## 2. DOM Removal

JavaScript identifies unwanted elements and removes them from the page.

This keeps the page clean without requiring users to close pop-ups manually.

## 3. MutationObserver

Some websites load content dynamically after the initial page load.

To handle this, the script uses the JavaScript `MutationObserver` API.

It monitors changes to the page and detects unwanted elements that are added later.

## 4. Scroll Restoration

Some pop-ups prevent scrolling by modifying the page's CSS properties.

When a supported pop-up is removed, the script can restore the page's scrolling behavior.

## Execution

The userscript runs automatically on websites matching its configured URL patterns.

It checks for supported elements and applies the appropriate removal logic.

## Limitations

Annoying Pop-up Remover does not:

- Bypass paywalls.
- Bypass login requirements.
- Accept or reject cookies.
- Modify user accounts.
- Collect personal information.

---

[Back to Home](Home)
