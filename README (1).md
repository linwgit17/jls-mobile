# JLS Mobile v0.2

Update the existing GitHub Pages repository at the same URL. Upload the six app files at the repository root, plus the materials folder. Do not change the app URL or uninstall the existing home-screen app. This release retains the v0.1 IndexedDB name and keys, and manifest identity.

## Materials
1. In Desktop v3.1 select Export to iPhone (materials only).
2. Locate Shared Resources/Mobile Exports/JLS_mobile_materials.json.
3. Review the JSON before public distribution. Desktop exports may include local media paths and full dialogue/translation content. Remove private paths (episode media fields can contain just the original basename), and publish only content you have rights to share.
4. Upload the reviewed file to materials/JLS_mobile_materials.json in the GitHub repository. Replace this same file for subsequent updates. The website package does not contain your live database export.
5. Open the existing PWA online and tap Refresh materials. Startup also checks for the hosted snapshot. Newer segment revisions merge into local storage; older revisions do not replace newer segments. Absent segments are retained. Network/parse failures leave the last saved materials intact. No cloud progress sync.

## Videos
Use Import local video in Library. Matches episode ID, title or source basename (with optional _320p/_480p/_720p suffix). If ambiguous or unmatched, choose the episode manually. Existing imported videos remain in IndexedDB. No video upload to GitHub. Progress and favorites remain local; back up under Settings. iOS can evict storage; keep original files.

## Interface
Collapsible episodes, plain segment links, last position, compact playback toolbar (previous, play sentence, next, loop, speed, toggle video, play segment), watching/balanced/reading modes, font sizes and language visibility in Settings. Desktop wide view has a draggable divider; phone layout stacks video above script. Explanation controls are inside the script pane. Existing word lookup and review remain. Major grammar redesign deferred.

If an old app shell appears, close and reopen online after GitHub Pages deployment, then reopen once more after the service worker updates. Do not clear website data. Test airplane mode after the app has loaded materials and videos locally.
