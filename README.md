# Boy29Hot Icons Collection

Public collection of icon files in PNG and ICO formats. This repo is organized to make it easy to upload, browse, and download a large icon set (500+ icons, ~1GB).

Repository layout
- `icons/png/` — PNG source files (organize by category or size if you like)
- `icons/ico/` — ICO files
- `icons/preview/` — generated thumbnails (recommended 128x128 or 96x96 PNG)
- `index.json` — metadata catalog used by the gallery
- `gallery/` — static web gallery (can be published with GitHub Pages)

Quick decisions made for you
- Repo visibility: public
- Recommended license: CC0 (included in LICENSE)
- Large binary storage: Git LFS recommended (this repo contains ~1GB of icons)

Using Git LFS (recommended)
1. Install Git LFS: https://git-lfs.github.com/
2. In your local clone:
```bash
git clone git@github.com:mixsam92/Boy29Hot-Icons-Collection.git
cd Boy29Hot-Icons-Collection
git lfs install
# Ensure .gitattributes is present (we added it)
# Add your icons into icons/png/ and icons/ico/
# Then commit and push — files matching *.png and *.ico will be tracked by LFS
git add .
git commit -m "Add icons"
git push origin main
```

If you already pushed binary files without LFS, see GitHub docs on migrating to LFS.

Uploading via web UI (for small batches)
- Go to the repo → Add file → Upload files → drag & drop into the appropriate folder (icons/png or icons/ico) → Commit.

index.json (metadata)
- The gallery reads `index.json` at the repository root. Example entry:
```json
[
  {
    "name": "example-icon",
    "filename": "icons/png/example-icon.png",
    "formats": ["png","ico"],
    "sizes": ["64x64","32x32"],
    "tags": ["social","logo"],
    "license": "CC0"
  }
]
```
- Keep `index.json` updated when you add new icons. If you prefer automation, I can add a GitHub Action to regenerate it from the `icons/` tree.

Gallery (GitHub Pages)
- To publish the gallery: go to the repository Settings → Pages → Branch: `main`, Folder: `/gallery` → Save.
- The gallery will read `/index.json` and display icons listed there. Put preview thumbnails under `icons/preview/` or set `filename` in `index.json` to the PNG to use as the image source.

Contributing
- Add icons under `icons/png/` and `icons/ico/` and update `index.json` with metadata.
- Open a Pull Request for review or push directly if you control the repository.

Next steps I performed
- I added the recommended files to the repository so you can start uploading icons and enable GitHub Pages for the gallery.

If you want, I can also:
- Add a GitHub Action to generate thumbnails automatically on push (requires ImageMagick),
- Create a release ZIP with all icons,
- Or add scripts to help bulk-generate `index.json` from the file tree.