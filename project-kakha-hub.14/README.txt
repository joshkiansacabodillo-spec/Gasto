PROJECT KAKHA FARM HUB - standalone app (no XAMPP, PHP or database)
Tabs: Home | Flocks | Daily | Hatchery | Broilers | Money

Upload to GitHub Pages
1. Create a GitHub repo (for example: project-kakha) and upload everything in this folder. index.html must be at the top level.
2. Settings > Pages > Deploy from a branch > main > / (root) > Save.
3. Open https://YOUR-USERNAME.github.io/REPO-NAME/ on your phone, then install it:
   Android (Chrome): menu > Install app.   iPhone (Safari): Share > Add to Home Screen.
   iPhone: the installed app has its own storage separate from Safari, so install first, then enter data.

Data
- Saved on the device only. Use Home > Download backup / Restore backup regularly (covers farm data, broilers and receipt photos).
- Restoring adds missing records and never overwrites what is already on the device.

Deleting a flock
- Flocks tab > Manage > Delete flock asks you to type yes, then asks what happened (culled, sold, wiped out by disease, butchered for own use).
- The flock, its daily logs, liquid protocols and vaccines are kept under Flocks > Deleted flocks. They are included in backups.

Where the numbers live
- Feeding table (grams per bird by age) and feed phases: function guide() in index.html.
- Broiler benchmark, feed per bird and triggers: BENCH, CUM and TRIG near the top of the broiler script.

Updating later: change project-kakha-v14 to -v15 inside sw.js so phones pick up the new version.
