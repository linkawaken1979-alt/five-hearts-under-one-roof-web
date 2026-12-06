# Five Hearts under One Roof - WebGL build

Playable WebGL build of Five Hearts under One Roof (Unity 2022.3.62f2 export) with all 631 MP4 cutscenes.

The large files - `Build/FiveHeartsUnderOneRoofWeb.data` (176 MB) and every clip in `StreamingAssets/video/` (23 GB) - are stored with Git LFS, so clone with LFS enabled.

## Run it

```bash
git lfs install
git clone https://github.com/linkawaken1979-alt/five-hearts-under-one-roof-web.git
cd five-hearts-under-one-roof-web
python -m http.server 8000
```

Open http://127.0.0.1:8000/ in a desktop browser. Opening `index.html` straight from `file://` will not work.

## Notes

- Full checkout is about 24.9 GB, so the clone pulls roughly 24 GB of LFS content.
- `Build/FiveHeartsUnderOneRoofWeb.framework.js` carries the patched `WebVideo` overlay bridge that plays the MP4 cutscenes on WebGL.
- If the clips are missing after cloning, run `git lfs pull`.
