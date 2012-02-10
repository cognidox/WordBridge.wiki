## Changes between release 0.4 and 0.5 (unreleased)

* **bug** - When using the Joomla 1.6+ component, search area restrictions were ignored, with results from blogs always being included. (GH #23)
* **bug** - When running on Windows, dates for posts would not format correctly (GH #18)
* **bug** - When using the Joomla 1.6+ component, turing off the *Show Page Heading* setting in the *Page Display Options* settings had no effect. Now, turning off page headings will hide both the blog heading and sub-title. (GH #18)
* **enhancement** - WordPress *more* page breaks are now respected, appearing as a link to "Read the rest of this entry". (GH #22)
* **enhancement** - Supports self-hosted WordPress installations when used in conjunction with the *WordPress Pro* WordPress plugin. (GH #9)
* **enhancement** - The Joomla 1.6+ component now shows blog titles enclosed in an HTML *&lt;h2&gt;* element.

## Changes between release 0.3 and 0.4

* **enhancement** - The cache timeout for individual blogs can be controlled through menu parameters