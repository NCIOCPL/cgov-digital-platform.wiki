## Discussion
What do we do about folder paths of images when we move them to the new system?

The image field does not have information in the wiki. (Not even the label).
I am going to call the field "Image" but there are some other questions:
* Is there ever a max height and width of the uploaded image? No
* What image types are allowed? JPG, JPEG, PNG, GIF
* Is there a minimum resolution/dimensions? No, but the minimum recommended width is 610px
* Is there a maximum file size? 10MB
* Is there any help text? 
Change original source to "Where did the image come from? Example: iStock. This field does not display on the front end". 
Delete reuse permission field.
Add to alt text help "This text will be used by screen readers, search engines, or when the image cannot be loaded. Example: "Photo of a scientist in the laboratory."
At the cropping tool section next to or underneath the header "CROP IMAGE" we need to explain how to make crops. Add text "Click on image or resize to set crop."
After the helper text for caption and credit add "This field displays on the front end."
What guidance should we give for alt text? "Enter "" for no alt text"? Or leave field blank if we don't require this.

What should the pathing be?  year/month seems to be fine since this will not be exposed on the front-end.

Also to note: In Drupal the image field contains the alt text too. It is set to required on the file.

# System Wide Crops
The following are all of the crops that are available to be configured within the system. Not every image type needs to use these crops, but they should be reused whenever the same aspect ratio/sizes are needed.

## Freeform
* **Name**: Freeform
* **Machine Name:** freeform
* **Description:** This is a freeform crop to be used by lead or contextual images.
* **Aspect Ratio:** N/A
* **Soft Limits**
  * **Width:** 970
  * **Height:** N/A
## Thumbnail
* **Name**: Thumbnail
* **Machine Name:** thumbnail
* **Description:** A crop used for lists.
* **Aspect Ratio:** 4:3
* **Soft Limits**
  * **Width:** 194
  * **Height:** 146
## 4x3
* **Name**: 4x3
* **Machine Name:** 4x3
* **Description:** This is the crop that is used for feature cards, social media, and lists. 
* **Aspect Ratio:** 4:3
* **Soft Limits**
  * **Width:** 324
  * **Height:** 243
## 3x4
* **Name**: 3x4
* **Machine Name:** 3x4
* **Description:** For future use.
* **Aspect Ratio:** 3:4
* **Soft Limits**
  * **Width:** 243
  * **Height:** 324
## 1x1
* **Name**: 1x1
* **Machine Name:** 1x1
* **Description:** For future use.
* **Aspect Ratio:** 1x1
* **Soft Limits**
  * **Width:** N/A (?)
  * **Height:** N/A (?)
## 16x9
* **Name**: 16x9
* **Machine Name:** 16x9
* **Description:** This is used on CTHP and Multimedia cards.
* **Aspect Ratio:** 16x9
* **Soft Limits**
  * **Width:** 577
  * **Height:** 324
## 9x16
* **Name**: 9x16
* **Machine Name:** 9x16
* **Description:** For future use.
* **Aspect Ratio:** 9x16
* **Soft Limits**
  * **Width:** 324
  * **Height:** 577

Notes:
* Freeform - (not required) crop for article style if the editor does not want to crop the source image outside of the CMS
* Thumbnail (required) - 4x3 aspect ratio, but needs a tighter crop  
* 4x3 (required) - maps to Featured and Social Media
* 3x4 (required)
* 1x1 (required)
* 16x9 (not required) - Maps to Pano
* 9x16 (not required)

# Image Styles
These are the definitions of the various image "uses" throughout the site. You can produce multiple images from a single crop and use them in different ways across the site. These styles should match to their usage throughout the site. For example, in the migration, we will have only one Featured Card image style, using the 4:3 crop, which will be used for all feature cards. However we could have 1 for the inline feature card, the widest of the feature cards; then the primary/secondary could have their own style with a smaller image, both using the 4:3 crop. This will result in better Page Speed scores as we are reducing image sizes and therefore reduce download times.

Because the current Cancer.gov images are set to widths that are not exactly the crops (e.g. 425x319 vs a true 4:3 which would be 424x318) we are only scaling to the width of the current site and not forcing the width and height.

## Article
* **Name:** Article
* **Machine Name:** cgov_article
* **Effects:**
  * Manual Crop using *Freeform* crop
  * Scale width 970

## Display Enlarge
* **Name:** Display Enlarge
* **Machine Name:** cgov_display_enlarge
* **Effects:**
  * Manual Crop using *Freeform* crop

## Thumbnail
*Unfortunately Drupal ships with its own thumbnail generator for every image. We want to use it in the editing interfaces, so we can't remove it. Its name is "Crop thumbnail" and has an additional "Thumbnail (100x100)" -- please do not confuse them with our thumbnail image.*
* **Name:** Thumbnail
* **Machine Name:** cgov_thumbnail
* **Effects:**
  * Manual Crop using *Thumbnail* crop
  * Scale width 228

## Featured
* **Name:** Featured
* **Machine Name:** cgov_featured
* **Effects:**
  * Manual Crop using *4x3* crop
  * Scale width 425

## Social Media
* **Name:** Social Media
* **Machine Name:** cgov_social_media
* **Effects:**
  * Manual Crop using *4x3* crop

## Panoramic
* **Name:** Panoramic
* **Machine Name:** cgov_panoramic
* **Effects:**
  * Manual Crop using *16x9* crop
  * Scale width 785

## Placeholders
In order for a crop to be added to the image upload, it must be used in a style. So these are placeholders for the future images.
* **Name:** 1x1_placeholder
  * **Machine Name:** cgov_1x1_placeholder
  * **Effects:**
    * Manual Crop using *1x1* crop
* **Name:** 3x4_placeholder
  * **Machine Name:** cgov_3x4_placeholder
  * **Effects:**
    * Manual Crop using *3x4* crop
* **Name:** 9x16_placeholder
  * **Machine Name:** cgov_9x16_placeholder
  * **Effects:**
    * Manual Crop using *9x16* crop



# cgov_image

## Naming
* **Display Name:** Image
* **Machine-readable Name:** cgov_image

## Description
Image media type that includes appropriate crops for use on the page, in feature cards, and social media sharing.

### Common Media Fields
#### Caption
  * **Field Name:** field_caption
  * **Label:** Caption
  * **Type:** [simple wysiwyg](Common-Fields-WYSIWYG#simple)
  * Not required
  * Tooltip Text: Enter image caption [Displays below image]
  * **Cardinality:** 1
  * **Translatable:** Yes

#### Alt Text
  * **Field Name:** field_alt_text
  * **Label:** Image Alt Text
  * **Type:** Text (plain)
  * Not Required 
  * Tooltip Text: Description of the image to be used by screen readers. Should not be the same as caption. Images that are only decorative should have empty alt text.
  * **Translatable:** Yes
  * Should output "" when no alt text is not entered
#### Accessible Text Version
  * **Field Name:** field_accessible_version
  * **Label:** Accessible Text Version
  * **Type:** Text (plain)
  * Not Required
  * Max Characters: currently no limit
  * Tooltip Text: Details to supplement alt text. [Used when an alt tag alone is not sufficient to describe a complex chart, diagram, and/or infographic]
  * **Translatable:** Yes

### Unique Fields to This Content Type
#### Credit
  * **Field Name:** field_credit
  * **Label:** Photo Credit
  * **Type:** Text (plain)
  * Not Required (not currently required but should this be?)
  * Max Characters: 250
  * Tooltip Text: Enter full name of photographer or copyright owner, such as Jane Doe, Getty Images, or iStock.
  * **Translatable:** Yes

#### Original Source
  * **Field Name:** field_original_source
  * **Label:** Original Source
  * **Type:** Text (plain)
  * Not required
  * Max Characters: 250
  * Tooltip Text: Used to provide a source for the content, such as VOL id or link from external site. [Does not display on front-end]
  * **Cardinality:** 1
  * **Translatable:** Yes?? (if Spanish is using same image, wouldn't the source be the same?)

#### The Image
  * **Field Name:**
  * **Label:**
  * **Type:** Image
    * **Form Widget:** Widget Cropping Tool with Crops:
       Freeform (Required)



#### Override Image (use manual upload)
  * Not required (and not preferred!)
  * Field Names:
    * Feature Card Override (overrides 4x3 for feature card)
      * **field name:** field_override_img_featured
      * **label:** Feature Card Override 
    * Social Media Override (overrides 4x3 for social media)
      * **field name:** field_override_img_social_media
      * **label:** Social Media Override 
    * Thumbnail Override (overrides thumbnail crop)
      * **field name:** field_override_img_thumbnail
      * **label:** Thumbnail Override 
    * Panoramic Override (overrides panoramic crop)
      * **field name:** field_override_img_panoramic
      * **label:** Panoramic Override 



#### Name
Image name in system 
  * **Field Name:** *This should be the Entity(node, media) Title*
  * **Label:** Name 
  * **Type:** *This should be the Entity(node, media) Title*
  * **Required:** Yes
  * **Max characters:** 255
  * **Tooltip Text:** This is the name of the image, to be displayed in the system.
  * **Cardinality:** 1
  * **Translatable:** Yes 

#### Display Enlarge 
  * **Field Name:** field_display_enlarge
  * **Label:** Display Enlarge
  * **Type:** Checkbox
  * **Required:** No
  * **Tooltip Text:** When checked, this will display the Enlarge overlay when the image is embedded on a page.
  * **Cardinality:** 1
  * **Translatable:** Yes 
  * Validations/Rules: When this is checked, enlarge options appears on the lead image, and links to the full original image

### Additional Behaviors
* If accessible text is provided, the text needs to become a page.
* If there's no accessible text provided, display a 404 error.

## Form Display Order 
* Language
* Name
* The Actual Image + Crops (use cropping widget)*
* Alt Text
* Caption
* Original Source
* Photo Credit
* Accessible Text Version
* Display Enlarge
* Thumbnail Override
* Social Media Override
* Feature Card Override
* Panoramic Override 

# cgov_context_image

## Naming
* **Display Name:** Contextual Image
* **Machine-readable Name:** cgov_context_image

## Description
Image media type that for use within the WYSIWYG or body content of the page (contextually).  Only includes the freeform crop.

### Common Media Fields
#### Caption
  * **Field Name:** field_caption
  * **Label:** Caption
  * **Type:** [simple wysiwyg](Common-Fields-WYSIWYG#simple)
  * Not required
  * Tooltip Text: Enter image caption [Displays below image]
  * **Cardinality:** 1
  * **Translatable:** Yes

#### Alt Text
  * **Field Name:** field_alt_text
  * **Label:** Image Alt Text
  * **Type:** Text (plain)
  * Required 
  * Tooltip Text: Description of the image to be used by screen readers. Should not be the same as caption. Images that are only decorative should have empty alt text.
  * **Translatable:** Yes

#### Accessible Text Version
  * **Field Name:** field_accessible_version
  * **Label:** Accessible Text Version
  * **Type:** Text (plain)
  * Not Required
  * Max Characters: currently no limit
  * Tooltip Text: Details to supplement alt text. [Used when an alt tag alone is not sufficient to describe a complex chart, diagram, and/or infographic]
  * **Translatable:** Yes

### Unique Fields to This Content Type
#### Credit
  * **Field Name:** field_credit
  * **Label:** Photo Credit
  * **Type:** Text (plain)
  * Not Required (not currently required but should this be?)
  * Max Characters: 250
  * Tooltip Text: Enter full name of photographer or copyright owner, such as Jane Doe, Getty Images, or iStock.
  * **Translatable:** Yes

#### Original Source
  * **Field Name:** field_original_source
  * **Label:** Original Source
  * **Type:** Text (plain)
  * Not required
  * Max Characters: 250
  * Tooltip Text: Used to provide a source for the content, such as VOL id or link from external site. [Does not display on front-end]
  * **Cardinality:** 1
  * **Translatable:** Yes?? (if Spanish is using same image, wouldn't the source be the same?)

#### The Image
  * **Field Name:**
  * **Label:**
  * **Type:** Image
    * **Form Widget:** Widget Cropping with Crops:
       Freeform (Required)

#### Name
Image name in system 
  * **Field Name:** *This should be the Entity(node, media) Title*
  * **Label:** Name 
  * **Type:** *This should be the Entity(node, media) Title*
  * **Required:** Yes
  * **Max characters:** 255
  * **Tooltip Text:** This is the name of the image, to be displayed in the system.
  * **Cardinality:** 1
  * **Translatable:** Yes 

#### Display Enlarge 
  * **Field Name:** field_display_enlarge
  * **Label:** Display Enlarge
  * **Type:** Checkbox
  * **Required:** No
  * **Tooltip Text:** When checked, this will display the Enlarge overlay when the image is embedded on a page.
  * **Cardinality:** 1
  * **Translatable:** Yes 
  * Validations/Rules: When this is checked, enlarge options appears on the image, and links to the full original image

### Additional Behaviors
* If accessible text is provided, the text needs to become a page.
* If there's no accessible text provided, display a 404 error.

# Image Templates:
* Image Centered
* Image Centered Full
* Image Left Medium
* Image Left Small
* Image Right Medium
* Image Right Small

# Example URLs:
* Image Right Medium: https://www.cancer.gov/about-cancer/understanding/what-is-cancer
* Image Centered (see middle of the page): https://www.cancer.gov/about-cancer/understanding/what-is-cancer


## Form Display Order 
* Language
* Name
* The Actual Image + Crops (use cropping widget)*
* Alt Text
* Caption
* Original Source
* Photo Credit
* Accessible Text Version
* Display Enlarge
* Feature Card Override
* Social Media Override
* Thumbnail Override
* Panoramic Override 

`<table>
<th>image crops</th>
<th>1441</th>
<th>1440-->1025</th>
<th>1024</th>
<th>768</th>
<th>640</th>
<th>320</th>

<tr>
<td>article (25%)</td>
<td>209w</td>
<td>171w</td>
<td>243w</td>
<td>185w</td>
<td>610w</td>
<td>290w</td>
</tr>

<tr>
<td>article (40%)</td>
<td>334w</td>
<td>274w</td>
<td>388w</td>
<td>295w</td>
<td>610w</td>
<td>290w</td>
</tr>

<tr>
<td>article (center)</td>
<td>626w</td>
<td>514w</td>
<td>728w</td>
<td>554w</td>
<td>610w</td>
<td>290w</td>
</tr>

<tr>
<td>article (center full)</td>
<td>835w</td>
<td>685w</td>
<td>970w</td>
<td>738w</td>
<td>610w</td>
<td>290w</td>
</tr>

<tr>
<td>feature card (primary)</td>
<td>324x243</td>
<td>260x195</td>
<td>281x211</td>
<td>196x147</td>
<td>174x131</td>
<td>78x59</td>
</tr>

<tr>
<td>feature card (secondary)</td>
<td>324x243</td>
<td>260x195</td>
<td>273x205</td>
<td>196x147</td>
<td>174x131</td>
<td>78x59</td>
</tr>

<tr>
<td>feature card (multimedia)</td>
<td>400x300</td>
<td>333x250</td>
<td>330x248</td>
<td>245x184</td>
<td>202x152</td>
<td>96x72</td>
</tr>



<tr>
<td>feature card (inline)</td>
<td>345x259</td>
<td>270x204</td>
<td>425x319</td>
<td>309x232</td>
<td>165x124</td>
<td>69x52</td>
</tr>

<tr>
<td>thumbnail (topic page)</td>
<td>194x146</td>
<td>156x118</td>
<td>228x171</td>
<td>170x127</td>
<td>no display</td>
<td>no display</td>
</tr>

<tr>
<td>thumbnail (landing page)</td>
<td>170x128</td>
<td>137x103</td>
<td>137x103</td>
<td>98x74</td>
<td>no display</td>
<td>no display</td>
</tr>

<tr>
<td>thumbnail (blog series)</td>
<td>98x74</td>
<td>142x107</td>
<td>204x153</td>
<td>155x117</td>
<td>no display</td>
<td>no display</td>
</tr>


<tr>
<td>panoramic (landing pages multimedia)</td>
<td>785x441</td>
<td>652x366</td>
<td>646x363</td>
<td>476x267</td>
<td>390x219</td>
<td>177x99</td>
</tr>

<tr>
<td>panoramic (CTHP)</td>
<td>577x324</td>
<td>479x269</td>
<td>475x267</td>
<td>362x203</td>
<td>no display</td>
<td>no display</td>
</tr>
</table>