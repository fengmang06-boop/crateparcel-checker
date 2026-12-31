# Rehearse a drive move without your music

[Download the checker and this drill as one ZIP](https://github.com/fengmang06-boop/crateparcel-checker/archive/refs/heads/main.zip). Extract it first. Open CrateParcel-Free.html in desktop Chrome or Edge. You can disconnect from the network. These three tiny WAV files are generated silence with different marker bytes, with no musical recording. You may use and share the drill files freely.

## First try the broken collection

1. Open **01-broken.xml**. Keep both playlists selected and leave the played-only filter off.
2. Select the entire **Sources** directory. Confirm **D:/Sources/** as its original folder even on a computer with no D drive. The XML uses a fictional drive.
3. Inspect the three problems. The red file uses a lowercase “s” in the XML. Gone.wav is absent. One playlist still points to the old location. Never guess a replacement based on name and size. The blue and red copies of Side A.wav both have 16,044 bytes but different SHA-256 values in [SHA256.txt](SHA256.txt).

## Check the repaired example

Open **02-ready.xml**, link **Sources** again and select both playlists. Expect **0 unresolved entries**, **3 files**, **5 references**, **49,732 bytes** and **2 files sharing a name**. You can finish here for free. For your own collection, locate missing originals in a backup, fix paths in a working copy of the library and export a fresh XML. Preserve filename case.

## When the folder check and Relink disagree

Suppose you copied a drive and kept its subfolders. Two sets each have a recording called **Side A.wav**. Which check can tell them apart? Run this offline exercise using the files in the ZIP above. It has three recordings. The separate **Try sample with duplicates** button uses four.

1. Start with **02-ready.xml** linked to **Sources** as described above. The folder check follows the Red and Blue subfolders. It finds all three paths and keeps five playlist positions. If you still have that layout, keep the subfolders together.
2. Click **Relink XML**. Confirm that **02-ready.xml** is shown, then choose **Sources** under **Choose music folder**. Expect **1 / 3 candidates**. Relink searches for files after a reorganization. It requires a unique name on both sides and the same recorded size. Both copies of Side A.wav stay unresolved. Buying the full app will leave those two paths unchanged.
3. Select **Candidates**. Only **Red/夜色.wav** appears. Click **Save review JSON**. Open the download in a text editor. It covers all three tracks, including the two marked `duplicateXML`. Filters change the view only. Keep real reports private because they contain library paths.
4. Inside Relink, use **Choose old XML** to switch to **01-broken.xml**. Choose **Sources** again. Expect **0 / 3 candidates**, a missing Gone.wav and a broken playlist reference warning. The title still says 夜色, which cannot establish the recording's identity. Check the warning in the window as well as the report. Fix the broken reference in a working copy of the source library before attempting an export.
5. Close Relink. The original **02-ready.xml** folder check still shows all three paths. Keep your backups. With real recordings, confirm the actual drive and listen to both versions before changing paths.

We make CrateParcel and prepared this exercise with AI assistance. All steps above are free. The optional USD 9 app can save approved paths to a new XML after you enter the real folder path. It cannot distinguish the two same-name tracks in Relink or restore missing audio.

## Fix an ambiguous match

A common mistake is to link a whole drive and then add a subfolder of that same drive. The checker sees two possible sources for each affected track. **Unlink** removes a folder from the current check and leaves the files on disk.

Try both layouts with **02-ready.xml**. Keep both playlists selected and the played-only filter off.

| Action | What you should see |
| --- | --- |
| Link Sources to D:/Sources/ once | 0 issues |
| Also link Red to D:/Sources/Red/ | 2 rows marked **Ambiguous match** under **Issues** |
| Unlink just Red | 0 issues. Sources already covers Red. |
| Unlink Sources too | 3 unlinked files |
| Link Blue to D:/Sources/Blue/ and Red to D:/Sources/Red/ separately | 0 issues, 5 references, 49,732 bytes |

Use one parent folder when the original directory tree is intact. If the folders now live on separate drives, use the last layout. For each child, choose its exact original XML folder in the dropdown. Both contain Side A.wav. A zero issue count cannot prove that you picked the right recording. Check the original drive and a few tracks by ear before copying a real set.

## Offline checklist after moving a real set

- [ ] Keep the original drive and a database backup intact. Use a fresh destination. Avoid simultaneous writes. Check the list of omitted tracks if you excluded anything.
- [ ] Check each file against its original, especially equal-size tracks with the same name. Listen to both on real material. The marker bytes in this exercise are for byte comparisons only.
- [ ] If using the full packer, inspect VERIFIED.txt and manifest.csv before moving the folder. A successful copy check covers that copy operation only.
- [ ] Move the **whole folder** with Audio and the relative M3U8 files together. Eject the original drive safely, disconnect networking and open each playlist locally. For this example Early has red, the Unicode filename, then red again. Late has blue then red.
- [ ] XML locations are absolute. Generate the XML using the final full directory path. If the drive letter or folder changes, regenerate using the final location. Inspect a separate test library before switching. Check the paths, cue and loop positions, BPM, track order, duplicates and missing-file count. Keep the original drive until every check passes.
- [ ] Prepare any player USB separately in rekordbox. This drill tests file paths and bytes. It does not certify a device database or a particular rekordbox import version.

## Optional purchase and recovery

Only the [full offline packer](https://crateparcel.comet-mink-8698.chatgpt.site/?src=github#full) requires payment. USD 9 once, sold by MENSSKULL. Start from the store. Stripe returns you to a private download page. Keep it open and bookmark the private URL. Payment checks usually take 5–30 minutes. They depend on the seller’s computer being online. Outages can take longer. If your device goes offline, reconnect and reopen the bookmark. [Recover a download](https://crateparcel.comet-mink-8698.chatgpt.site/order) in the same browser with cookies for up to 30 days. No automatic delivery email is promised.

If charged, do not pay again. After 30 minutes without access, or for refund help, contact service@mensskull.com with the purchase date and receipt number. Never post private URLs or receipts on GitHub. Do not send card details or your library.
