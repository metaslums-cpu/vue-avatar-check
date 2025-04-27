# Profile Picture Checker

Check a profile picture

A single-purpose page: check a profile picture and see where it appears.

This is the Vue 3 component version of that page. It shows the face search widget from FaceSeek, so visitors can try the check without leaving.

Related: FaceSeek's API resources page, https://www.faceseek.online/resources#api.

## Get it running

- `npm install`
- Copy `.env.example` to `.env` and set `VITE_FACESEEK_REF`.
- `npm run dev`

```bash
npm run dev
```

## The snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## Notes

`FaceSeekWidget.vue` uses `<script setup>`, mounts the script tag in `onMounted`, re-mounts when props change and clears the container on unmount.

- With SSR (Nuxt) wrap the component in `<ClientOnly>`.
- Changing `kind` re-injects the script; the provider's script has to tolerate that.

Be kind with it: your own photos, or someone's with their say-so. More in [docs/NOTES.md](docs/NOTES.md).

---
Written for a real page, kept deliberately small. MIT licensed.
