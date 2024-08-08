## Create the favicon variations

1. Create the “generic” .svg version of the favicon.
   - The image needs to be at least 70x70, preferably 260x260 or larger.
   - Must have a 1:1 aspect ratio.
2. Upload to https://realfavicongenerator.net/.
3. Make any required changes to the settings.
   - In the "Favicon for iOS - Web Clip" section, it is recommended to add padding and a background color. (The generator site will default to black.)
4. Click the "Generate your Favicons and HTML code" button.
5. Wait for the site to finish processing.
6. Click the "Download you package" button.
7. Save the `favicon_package.zip` file.

## Create the new favicon package.

The generator site creates more icons than we need.

1. Unzip the `favicon_package.zip` file.
2. Copy these files to a new directory
   - `favicon.ico`
   - `apple-touch-icon.png`
   - `android-chrome-192x192.png`
   - `android-chrome-512x512.png`
3. Copy these files, changing the names as follows:
   - `android-chrome-192x192.png` to `favicon-192.png`
   - `android-chrome-512x512.png` to `favicon-512.png`
   - Copy the original “generic” .svg as `favicon.svg`
4. Create `manifest.webmanifest` with this content:

   **NOTE:** Replace `<<SITE_ID>>`* with the actual site ID number.  e.g. `...files/xnrzdm281/files/...`

    ```json
    {
      "icons": [
        {"type": "image/png", "sizes": "192x192", "src": "/sites/g/files/xnrzdm<<SITE_ID>>/files/favicons/favicon-192.png"},
        {"type": "image/png", "sizes": "512x512", "src": "/sites/g/files/xnrzdm<<SITE_ID>>/files/favicons/favicon-512.png"}
      ]
    }
    ```
5. Create a new `favicon.zip` containing:
   - `favicon.ico`
   - `favicon.svg`
   - `apple-touch-icon.png`
   - `favicon-192.png`
   - `favicon-512.png`
   - `manifest.webmanifest`

\* A given site's `<<SITE_ID>>` value can be identified by examining the URL of any uploaded file (as opposed to one that's part of the code base).  Uploaded files will have a segment similar to `.../g/files/xnrzdm211/files/...`, in this case the `211` is the site ID for CancerGov.

## Upload the new Favicon package

1. Login to the CMS site with an account having the `site_admin` role.
2. In the admin interface, navigate to `Configuration` > `User interface` > `Responsive favicons` (`/admin/config/user-interface/responsive_favicons`)
3. For "Favicons location", select "Upload zip file".
4. For "Path to responsive favicon files", enter `favicons` (**Note:** No leading or trailing spaces).
5. For "Favicon tags", enter the below (paths are relative to the `.zip` file):

   ```html
   <link rel="icon" href="/favicon.ico" sizes="32x32">
   <link rel="icon" href="/favicon.svg" type="image/svg+xml">
   <link rel="apple-touch-icon" href="/apple-touch-icon.png">
   <link rel="manifest" href="/manifest.webmanifest">
   ```
6. Verify that 'Remove default favicon from Drupal' is selected (this removes the reference to the built-in Drupal favicon).
7. Click the upload button to select your `favicon.zip` from the previous section.
8. Click the "Save configuration" button.

Changes will go into effect after the Drupal and Varnish caches have been cleared, plus Akamai.

Based on "[How to Favicon in 2024: Six Files that meet most needs](https://evilmartians.com/chronicles/how-to-favicon-in-2021-six-files-that-fit-most-needs)", [Evil Martians](https://evilmartians.com)

---

The time it takes to update the displayed icon image on a given search engine is dependent on the particular search engine.

In the specific case of Google, [their favicon documentation](https://developers.google.com/search/docs/appearance/favicon-in-search#:~:text=Google%20looks%20for%20and%20updates,to%20appear%20in%20search%20results.) states that they update the favicon when they reindex the home page, and that reindexing can be requested via the Google Search Console (even then however, the time frame is uncertain).