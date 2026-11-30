# capitals-frame

**Live:** https://ust-dh.github.io/capitals-frame/

Single-file interactive frame comparing the urban morphology of Chang'an and Heian-kyo: same
scale, same orientation, pannable (clamped), no zoom. English only, background `#FFF4DC`.

## Embed in WordPress

```html
<iframe
  src="https://ust-dh.github.io/capitals-frame/"
  title="Chang'an x Heian-kyo - urban morphology"
  loading="lazy"
  style="width:100%;height:760px;border:0;display:block;background:#FFF4DC;">
</iframe>
```

Wheel forwarding (once per page) so scrolling over the frame still scrolls the page:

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

## Update

Replace `index.html` in this repo (Add file → Upload files), commit; Pages republishes in about a
minute. Hard refresh (Ctrl/Cmd + Shift + R) to bypass the cache.

## Tuning

Top of the script block: `MARGIN` (whitespace around the drawing), `PAN` (drag travel), `A` / `B`
(city size, grid, gates), `LEGEND`.
