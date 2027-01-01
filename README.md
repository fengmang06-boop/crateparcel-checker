# CrateParcel Checker

Make a portable M3U8 playlist, check how much space your tracks need or compare two DJ backups byte by byte. One self-contained HTML file, no install or sign-up. Works offline.

[Open the free checker](https://crateparcel.comet-mink-8698.chatgpt.site/check?src=github) · [Download the free checker](https://crateparcel.comet-mink-8698.chatgpt.site/free.zip?src=github) · [Drive migration notes](https://crateparcel.comet-mink-8698.chatgpt.site/guide?src=github)

[Download the full free practice kit](https://github.com/fengmang06-boop/crateparcel-checker/archive/refs/heads/main.zip) · [Fix three intentional failures and check an offline move](Drive-drill/README.md)

**Both drives show five files and the same total size. Can you trust the copy?** [Compare two practice folders offline](Drive-drill/README.md#spot-a-bad-backup). Find a wrong recording and a case mismatch, then check a fresh copy. No music library or purchase required.

**Seeing “Ambiguous match” after adding a subfolder?** [Try the two folder layouts](Drive-drill/README.md#fix-an-ambiguous-match) with the offline sample. You can resolve overlapping links without renaming any audio.

## Find moved tracks without moving them again

**The folder check found everything, but Relink XML skipped tracks. Why?** [Compare both checks on the same three files](Drive-drill/README.md#when-the-folder-check-and-relink-disagree). See when to keep your existing layout, what the report contains and when a purchase would leave the problem unresolved.

[Try Relink XML for free](https://crateparcel.comet-mink-8698.chatgpt.site/relink?src=github). Choose **Try sample with duplicates**. Two of four tracks qualify. Both copies of Side A.wav stay unresolved even though their sizes match. Save the JSON report to see which paths need attention.

For your own files, back up the collection and export a UTF-8 rekordbox XML. Select the XML and the new parent folder in desktop Chrome or Edge. It checks the entire collection, including unlisted tracks. Search by title, artist, path or ID. Only exact filenames with known matching sizes and no duplicate names qualify. A match cannot prove it's the right recording. Keep reports private. The limits are 100 MiB of XML, 100,000 tracks and 100,000 files.

The free checker never rewrites your XML. The [full $9 app](https://crateparcel.comet-mink-8698.chatgpt.site/?src=github#full) saves a separate XML with only approved locations updated. You must enter the real folder path yourself. Unselected tracks keep their previous paths. Broken playlist references block that export. Test in a separate library before relying on the result. Neither edition edits the live database or restores missing audio.

## Take a PC playlist to a portable player

[Open the free M3U tool](https://crateparcel.comet-mink-8698.chatgpt.site/m3u?src=github) · [How to copy a playlist and its music to USB](https://crateparcel.comet-mink-8698.chatgpt.site/m3u-to-usb?src=github)

1. Download the practice kit above, extract it and open CrateParcel-Free.html in desktop Chrome or Edge. Select **Open M3U** and **Choose playlists**.
2. Pick both Day.m3u and Night.m3u8 inside Drive-drill/Sources. Link that same Sources folder. Confirm ./ as the playlist folder.
3. Expect five playlist entries and three distinct recordings totaling 49,732 bytes. Side A.wav occurs in both Red and Blue. These are distinct files. Day repeats the red one on purpose.
4. Save each **relative M3U8** to Sources next to Red and Blue. Open the result in a text editor to see the order. The exercise uses silent WAVs.

For real files, open UTF-8 playlists from one folder. You can use Windows or POSIX paths, local file URIs and relative paths. For ../ entries, enter the original absolute playlist folder first. Map the correct source directory by hand. If the folder tree is different, check every file and never choose a recording based on its name alone.

Free export keeps order and repeats. It saves paths only, without copying audio or retaining comments, metadata or cue points. All selected paths must resolve under one linked folder with no skipped entries. Limits are 100 playlists, 16 MiB combined and 100,000 entries. No streaming or HLS. Check your actual player before relying on a new playlist.

## Check a second drive before a gig

[Compare backups in your browser](https://crateparcel.comet-mink-8698.chatgpt.site/verify?src=github) or open the downloaded HTML and choose **Check a backup**. No XML or purchase is needed. Try the sample without granting disk access. It runs the same comparison on tiny synthetic files.

| What the sample finds | Why it matters |
| --- | --- |
| Mix.wav has different bytes | The two versions have identical lengths. Comparing sizes would miss the change. |
| Finale.wav is missing | A playlist alone cannot restore a recording. |
| Night.m3u8 line 4 is broken | A playlist can match the original byte for byte and still point to missing audio. |

For a real check in desktop Chrome or Edge, select two separate folders with the **same layout**. For example, compare the same exported set on two drives. Keep both drives connected and unchanged. Do not compare a reorganized pack against the pre-move library. An incomplete check needs a retry.

The checker reads files locally in 2 MiB chunks for byte comparisons. It checks exact relative paths of browser-visible files, including extras, and follows no external links. Empty folders are ignored. It inspects relative paths in UTF-8 M3U8 files on the copy, up to 8 MiB per list. Absolute paths, URLs and links leaving the selected folder require review. Each folder is limited to 100,000 files. The optional JSON report contains local paths. Keep it private.

Matching copies can both contain the wrong mix or a damaged recording. Keep your original, listen to the tracks and test the actual player separately. This cannot inspect a CDJ database.

## Try this two-drive rehearsal

1. Open CrateParcel-Free.html in desktop Chrome or Edge. Choose **Try 4 practice files**. No real music needed.
2. Six playlist references point to four distinct files. Two different files called Side A.wav must stay separate. Reusing one source path three times should only take space once.
3. Select **Played tracks only**. Expect two files and four references. Unplayed or missing PlayCount values are excluded. This is a filter, never a deletion.
4. Unlink a folder. Check Issues. For real data, check a few songs by ear as well. Path and size alone cannot identify a different recording with the same file size.

## Your files

Export a fresh UTF-8 rekordbox collection XML, up to 100 MiB. Choose playlists and optionally set a space budget in decimal GB. Link each folder to the corresponding original XML directory. Pay attention to case, overlapping roots and the correct drive. The browser may call directory selection an upload. The app reads the selected files locally. Check the source code or disconnect from the network before opening the downloaded HTML.

Only silent test files are included. No account, background requests, streaming downloads or database writes. This does not create a player USB. Keep your database and music backups. Use normal rekordbox device export for gigs.

## Share a reproducible issue

Open a GitHub issue with your operating system, browser, export version, expected count and actual count. A tiny made-up example is ideal. Please never post real file paths, your XML, audio, order details or private links. Which step was unclear when mapping a folder on a second drive?

## Scope

The checker is free to use. This is the complete client-side checker source in one file. For people who want verified audio copying, rebuilt playlists, a CSV inventory and rewritten XML for rekordbox XML input, we also offer a separate [USD 9 personal download](https://crateparcel.comet-mink-8698.chatgpt.site/?src=github#full). The free checks do not require a purchase. Built with AI assistance and tested with synthetic fixtures. Independent project, unaffiliated with AlphaTheta.
