Download the whole folder (24.9gb) on releases tab, or you can download the singlefile (RECOMMENDED) on here.

## What is in this repository

The playable build is distributed through the Releases tab. The Git tree holds only the files GitHub can store:

- `index.html` - player page; the canvas fills the window
- `Build/FiveHeartsUnderOneRoofWeb.loader.js` - Unity WebGL loader
- `Build/FiveHeartsUnderOneRoofWeb.framework.js` - build runtime with the patched `WebVideo` overlay bridge that plays the MP4 cutscenes on WebGL
- `Build/FiveHeartsUnderOneRoofWeb.wasm` - compiled game code
- `StreamingAssets/aa/` - Addressables catalog and settings

Not in Git because they exceed GitHub's file and repository limits: `Build/FiveHeartsUnderOneRoofWeb.data` (176 MB) and the 631 cutscenes in `StreamingAssets/video/` (23 GB, largest single clip 931 MB).
