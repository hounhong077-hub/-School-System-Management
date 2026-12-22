CYIS GitHub Pages — iPhone Responsive v18

This package updates the GitHub Pages wrapper (index.html + service worker) for iPhone.
It sizes the Apps Script iframe against iOS visualViewport so fixed toolbars can sit at the visible bottom edge.

Deploy:
1. Extract this ZIP.
2. Upload/replace ALL files in the repository ROOT.
3. Commit and wait for GitHub Pages to publish.
4. Fully close Safari / the installed CYIS Home Screen app, then reopen.
5. If the old shell remains, remove the old Home Screen shortcut and add it again from Safari.

IMPORTANT: Also deploy AttendanceDashboard_v19.html separately in Google Apps Script as the AttendanceDashboard HTML file, then update the Apps Script deployment to a new version.
The iframe target Apps Script URL remains the same as the supplied v16 package.
