# Customizing a Site's Favicon

## Create the favicon variations

- Create the “generic” .svg version of the favicon.
  - The image needs to be at least 70x70, preferably 260x260 or larger.
  - Must have a 1:1 aspect ratio.
- Upload to https://realfavicongenerator.net/.
- Make any required changes to the settings.
- Click the "Generate your Favicons and HTML code" button.
- Wait for the site to finish processing.
- Click the "Download you package" button.
- Save the `favicon_package.zip` file.

## Discard excess files.

The generator site creates more icons than we need.

The icon files we need are:

| | |
|-|-|
| 32 x 32   | favicon.ico |
| n/a       | .svg file   |
| 180 x 180 | Apple-touch PNG file |
| 192 x 192 | PNG |
| 512 x 512 | PNG |

Additionally, we need the generated manifest.webmanifest file.  This will take the form

```json
{
  "icons": [
    {"src": "/icon-192.png", "type": "image/png", "sizes": "192x192"},
    {"src": "/icon-512.png", "type": "image/png", "sizes": "512x512"}
  ]
}
```

The links uploaded to the responsive_favicons settings page should take this form, though with different filenames (except for favicon.ico) and the microsite’s upload directory.

<link rel="icon" href="/favicon.ico" sizes="32x32">
<link rel="icon" href="/icon.svg" type="image/svg+xml">
<link rel="apple-touch-icon" href="/apple-touch-icon.png"><!-- 180×180 -->
<link rel="manifest" href="/site.webmanifest">



Based on "[How to Favicon in 2024: Six Files that meet most needs](https://evilmartians.com/chronicles/how-to-favicon-in-2021-six-files-that-fit-most-needs)", [Evil Martians](https://evilmartians.com)
