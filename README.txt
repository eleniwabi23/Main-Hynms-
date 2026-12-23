MEZMUR — PDF COLLECTION

This version uses the supplied Mezmur-Background layout and player.
The index is grouped by the headings in the supplied PDF.
The collection contains 983 hymn entries in 37 sections.
The text was extracted from the PDF in reading order. Check the original PDF
for spelling and formatting where needed. Section introductions are shown
when you expand their headings.

ADD YOUR AUDIO
1. Put a recording in the audio/ folder, for example audio/001.m4a.
2. Open songs.js in a text editor.
3. Find the hymn by its title or id, such as "pdf-1".
4. Change its empty "audio": "" to "audio": "audio/001.m4a".
5. Save and upload songs.js and the recording to your hosting service.
6. Increase the SHELL version in sw.js when publishing updated app files.

No audio recordings are included. The original player, search, favorites,
theme, installation and offline features remain available.
When audio paths are added, the offline download button can save recordings
on a visitor's device.

PUBLISH
Upload the contents of Mezmur-PWA to your HTTPS hosting service.
index.html should be at the top level. No build step is required.
For local testing, run node serve.cjs and open http://localhost:8080
