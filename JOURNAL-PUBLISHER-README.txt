JOURNAL PUBLISHER — LEWIS STOCKTON

WHAT IT DOES
A small, private browser-based writing tool for creating Journal posts. It creates the article HTML, copies an optional cover image, and updates journal-posts.json so the Journal page lists the new entry automatically.

HOW TO USE
1. Keep the 'tools' folder in your website project on your computer. You do not need to publish the tools folder to GitHub Pages.
2. Open tools/Journal-Publisher.html in the latest Google Chrome or Microsoft Edge.
3. Write your title, date, category, short excerpt and article. Use the toolbar for bold, italic, headings, quotes and lists.
4. Optionally choose a cover image and click Preview entry.
5. Click 'Publish into website folder'. When prompted, select the main website folder — the one containing index.html, style.css and A_Writers_Nook.html.
6. Approve folder access. The tool writes the new article into journal/, stores a selected cover image in assets/journal/, and updates journal-posts.json.
7. Open GitHub Desktop. Review the changed/new files, commit and push them to publish the entry online.

IMPORTANT
- Use Chrome or Edge on Windows. The tool uses the browser's local folder-access feature and does not upload your writing anywhere.
- The publisher tool is intended to run locally. Keep tools/Journal-Publisher.html on your computer; it does not need to be committed or uploaded to the public website.
- Keep journal-posts.json in the website root. The Journal page reads this file to build its list of posts.
- Do not delete old article files when updating the site.
- If the browser asks, grant read/write access to your website folder.
