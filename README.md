# JLS Mobile v0.3 — Vocabulary & Grammar

## Upgrade from v0.2 (do not uninstall)
1. Back up learning progress in Settings on your iPhone.
2. In Desktop v3.3, click **Export to iPhone** and select all three JSON exports. Videos are optional and remain local.
3. Unzip this website package. In your existing `linwgit17/jls-mobile` GitHub repository, replace the root `index.html`, `app.js`, `style.css`, `sw.js`, `manifest.webmanifest`, `icon-192.png`, and `icon-512.png`. The README is optional. Keep the existing `materials` directory and all existing JSON files until replaced. Do not create a nested version directory.
4. From `Shared Resources/Mobile Exports/`, upload your reviewed JSON files into the repository's existing `materials/` folder:
   - `JLS_mobile_materials.json`
   - `JLS_vocabulary.json`
   - `JLS_grammar.json`
5. Wait for GitHub Pages deployment to finish, then reopen the existing home-screen JLS online, at the same URL. If the old shell still appears, close and reopen again. In Library choose **Refresh materials**; the result reports each file independently.
6. Verify the Vocab and Grammar tabs load, and the existing video and progress remain available. Test offline after loading once online. No MP4 reimport is normally necessary.

The app stores all three data sources independently in the existing IndexedDB database (`jls-mobile-v3`, `files`). Old keys for videos, episode materials, preferences and progress are retained. Catalogs are combined by stable IDs in memory. Failed/older downloads retain saved data; episode segments continue merging by revision. The full vocabulary and grammar catalogs are complete snapshots, not incremental patches. Local manual JSON import remains available in Settings, including offline imports. Never clear the website data to force a refresh. iOS may evict local storage, so keep copies and backups. No cloud progress sync. Review any exported materials for private information and copyright permissions before making them public on GitHub Pages.

## v0.3 new features
- Five bottom tabs: Library, Learn, Vocab, Grammar, Review; Settings via top gear.
- Vocab: regular JLPT N1–N5, episode/segment, all vocabulary/expressions, or favorites. Combine level, word type (including ichidan/godan/suru), desktop category, subcategory, search and learning status. 50 entries per page; review all matching entries, not only the current page.
- Review: choose an episode and segment without opening it first, or use the Review segment vocabulary button in Learn. Select 10/20/30/50/100/all matches, Japanese→meaning, meaning→Japanese or alternating, random/catalog/missed-and-new-first. Reveal, then rate Again/Partial/Known. Counts at completion. Progress is shared by stable entry ID across regular and segment reviews. Priority is simple latest-rating/age ordering, not a new spaced-repetition algorithm. Search fields apply on Enter or leaving the field.
- Grammar: chapter → subcategory → family → construction, plus search, episode grammar, comparisons, particle and に guides, and exported practice questions. Entries show the exported formation, usage, distinctions, examples, related forms and linked dialogue occurrences. Tap an occurrence to open that sentence in Learn, then tap Play if its local video is available. No invented translations or examples for missing source fields. Dictionary examples stored only as `exampleJa` / `exampleEn` in the desktop are not included by the current v3.3 exporter; exported `examples` and published dialogue examples display when available.
- v0.2 playback and local-video storage preserved. No L3 or recognition changes in the mobile app.

## Validation
Actual v3.3 bundled catalog generation in a simulated browser yielded 8,087 vocabulary/expressions and 150 grammar records. The mobile app accepted the exported schemas and a desktop-derived Episode 1 snapshot. Simulated browser tests passed for N5 godan filtering, transfer of filters into review, fixed-direction rating/progress, segment review, grammar search/details/comparisons/particle guides/practice, and opening the episode UI. JavaScript syntax and ZIP integrity checked. Storage was mocked for this test because browser HTTP navigation was blocked. Actual service worker upgrade, IndexedDB persistence, iPhone playback and airplane-mode use have not been verified on a real device. This package does not include your latest live exports.

---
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
