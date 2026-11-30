# capitals-frame — GitHub Pages deployment

This folder is ready to publish as-is. `index.html` is the whole frame (no build step, no
dependencies, no external requests).

## 1. Publish it (web UI, no git required)

1. Go to https://github.com/new — Repository name: `capitals-frame` — Public — **Create repository**.
2. On the empty repo page click **uploading an existing file**.
3. Drag in everything from this folder:
   - `index.html`
   - `preview.png`
   - `.nojekyll` (optional, keeps GitHub from running Jekyll; harmless if hidden files are skipped)
4. **Commit changes**.
5. Repo → **Settings** → **Pages** → *Build and deployment*
   - Source: **Deploy from a branch**
   - Branch: **main** / **/(root)** → **Save**
6. Wait ~1 minute. The URL appears at the top of the Pages settings:

   ```
   https://YOUR-USERNAME.github.io/capitals-frame/
   ```

Open that URL in a browser first — the frame must work on its own before embedding.

## 2. Embed in WordPress

```html
<iframe
  src="https://YOUR-USERNAME.github.io/capitals-frame/"
  title="Chang'an x Heian-kyo - urban morphology"
  loading="lazy"
  style="width:100%;height:760px;border:0;display:block;background:#FFF4DC;">
</iframe>
```

If your site lets you paste that (unfiltered HTML), you are done. Add the wheel forwarder to the
page as well, otherwise a mouse wheel over the frame will not scroll the page:

```html
<script>
(function () {
  if (window.__capitalsWheel) return;
  window.__capitalsWheel = true;
  window.addEventListener("message", function (e) {
    var d = e.data;
    if (d && d.type === "capitals-wheel" && typeof d.dy === "number") window.scrollBy(0, d.dy);
  });
})();
</script>
```

If the `<iframe>` disappears again after saving, the site is filtering iframe tags out of post
content — that is a capability issue on the site, not something the markup can work around.

## 3. Updating later

Replace `index.html` in the repo (Add file → Upload files), commit, and GitHub Pages republishes
within a minute. No cache-busting needed beyond a hard refresh (`Ctrl/Cmd + Shift + R`).

## Notes

- The frame is 21 KB, English only, background `#FFF4DC`.
- Drag to pan (clamped to ±10% / 9% of the frame), no zoom, hover to compare wards, click a gate
  for its note.
- Tuning: `MARGIN` (whitespace around the drawing) and `PAN` (drag travel) at the top of the
  script block.
