# CrateParcel Checker

Check how much space selected rekordbox playlists need before copying local tracks to another drive. One self-contained HTML file, no install or sign-up. Works offline.

[Open the free checker](https://crateparcel.comet-mink-8698.chatgpt.site/check?src=github) · [Download the free checker](https://crateparcel.comet-mink-8698.chatgpt.site/free.zip?src=github) · [Drive migration notes](https://crateparcel.comet-mink-8698.chatgpt.site/guide?src=github)

[Download the full free practice kit](https://github.com/fengmang06-boop/crateparcel-checker/archive/refs/heads/main.zip) · [Fix three intentional failures and check an offline move](Drive-drill/README.md)

**Seeing “Ambiguous match” after adding a subfolder?** [Try the two folder layouts](Drive-drill/README.md#fix-an-ambiguous-match) with the offline sample. You can resolve overlapping links without renaming any audio.

## Try this two-drive rehearsal

1. Open CrateParcel-Free.html in desktop Chrome or Edge. Choose **Try 4 practice files**. No real music needed.
2. Six playlist references point to four distinct files. Two different files called Side A.wav must stay separate. Reusing one source path three times should only take space once.
3. Select **Played tracks only**. Expect two files and four references. Unplayed or missing PlayCount values are excluded. This is a filter, never a deletion.
4. Unlink a folder. Check Issues. For real data, check a few songs by ear as well. Path and size alone cannot identify a different recording with the same file size.

## Your files

Export a fresh UTF-8 rekordbox collection XML, up to 100 MiB. Choose playlists and optionally set a space budget in decimal GB. Link each folder to the corresponding original XML directory. Pay attention to case, overlapping roots and the correct drive. The browser may call directory selection an upload. The app reads the selected files locally. Check the source code or disconnect from the network before opening the downloaded HTML.

No music is included. No account, background requests, streaming downloads or database writes. This does not create a player USB. Keep your database and music backups. Use normal rekordbox device export for gigs.

## Share a reproducible issue

Open a GitHub issue with your operating system, browser, export version, expected count and actual count. A tiny made-up example is ideal. Please never post real file paths, your XML, audio, order details or private links. Which step was unclear when mapping a folder on a second drive?

## Scope

The checker is free to use. This is the complete client-side checker source in one file. For people who want verified copying, M3U8, CSV and rewritten XML, we also offer a separate [USD 9 personal download](https://crateparcel.comet-mink-8698.chatgpt.site/?src=github#full). The free checks do not require a purchase. Built with AI assistance and tested with synthetic fixtures. Independent project, unaffiliated with AlphaTheta.
