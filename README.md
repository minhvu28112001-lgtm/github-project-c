# GitHub Project C

A local WebGL build of the attached Unity project.

## Run

```powershell
npm start
```

Open `http://localhost:8080`. Unity WebGL builds should be served over HTTP; opening `index.html` directly may fail.

## Public hosting

This project is hosted on GitHub Pages. Unity persistent data is synchronized to IndexedDB in the player's browser.

GitHub Pages is static hosting and cannot store or export private player records to a central server. The page provides a player ID and save export/import controls so progress can be backed up or moved between browsers. Central server storage requires a database and authentication backend.
