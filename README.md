# A yearly checkup for your online footprint

Part of a checklist that includes passwords, old accounts and photos.

## Quick start

- Copy the folder into `wp-content/plugins/` and activate it.
- Settings, then FaceSeek widgets: enter your referral code.
- Put a shortcode in any post or page.

```bash
# in a post or page
[face_search_widget]
```

## When the widget does not show up

- Open the browser console and look for blocked requests to faceseek.online.
- Check that your ad blocker or Content-Security-Policy is not removing the script.
- Make sure you replaced `YOURCODE`, and that the code only contains letters, digits, dash and underscore.
- Some caching or security plugins strip third-party scripts from shortcodes; whitelist faceseek.online.

## The embed

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

## Elsewhere

Related: FaceSeek's API resources page, https://www.faceseek.online/resources#api.

Be kind with it: your own photos, or someone's with their say-so. More in [docs/NOTES.md](docs/NOTES.md).

## License

MIT
