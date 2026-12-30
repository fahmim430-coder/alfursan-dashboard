# Where the dashboard source lives

The GitHub Pages dashboard (index.html) is a built artefact. The editable source of the files.instinct.com File is the React project: src/main.tsx, src/App.tsx, src/History.tsx, src/data.ts, src/offers.ts, src/logos.ts, src/style.css, src/historyData.ts and src/photos/.

It is not committed here because it is large. The authoritative copy is the File's published revision, which can be restored into a workspace directory at any time:

    tools file checkout --file-id file-01M89PYWPFREYFMRVT38DX4RM3 --path /workspace/af-file-src

Add --revision-id to restore a specific revision. Then edit src/data.ts, run `tools file build` with a new operation id, check the preview, and `tools file publish` with the current generation.

A dated tarball also sits in /workspace/af-file-src-backup-20261230.tar.gz.

Page counts (posts, views, sentiment, per-day volume) are computed in App.tsx from src/data.ts, so the page never disagrees with the data. The GitHub Pages copy carries the same numbers and is patched by hand, so after any data change both surfaces must be checked against each other.
