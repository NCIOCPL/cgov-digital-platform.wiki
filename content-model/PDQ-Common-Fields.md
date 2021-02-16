These are fields which are only used by PDQ content types. Fields used across all content types appear on the [Common Fields page](Common-Fields)

### CDR ID
Identifies the content item's corresponding CDR document.
* **Field Name:** field_pdq_cdr_id
* **Label:** CDR ID
* **Type:** Number (integer)
* **Required:** Yes
* **Max characters:** 255
* **Tooltip Text:** Originating CDR document ID
* **Cardinality:** 1
* **Translatable:** Yes

### Audience
Identifies the content item's target audience
* **Field Name:** field_pdq_audience
* **Label:** Audience
* **Type:** List (text). Valid values are one of "Patients" or "Health Professionals".
* **Required:** Yes
* **Tooltip Text:** Identifies the content item's target audience
* **Cardinality:** 1
* **Translatable:** No

### Pronunciation Key
A term's pronunciation key, in the language of the node it appears on.
* **Field Name:** field_pdq_pronunciation_key
* **Label:** Pronunciation Key
* **Type:** text (plain)
* **Max characters:** 255
* **Required:** No
* **Tooltip Text:** Term's pronunciation key.
* **Cardinality:** 1
* **Translatable:** Yes

### Pronunciation Audio ID
CDRID of the pronunciation audio file for a term, in the language of the node it appears on.
* **Field Name:** field_pdq_pronunciation_id
* **Label:** Pronunciation Audio ID
* **Type:** Number (integer)
* **Max characters:** 255
* **Required:** No
* **Tooltip Text:** CDR ID of a pronunciation audio file.
* **Cardinality:** 1
* **Translatable:** Yes

### Display Elements and their front end mappings for PDQ CIS/DIS:

* H1 Page Title: node title
* Browser Metatitle: node title

  The **Browser Title** (`field_browser_title`) is populated from the CDR element `AltTitle` with 
  the attribute of `TitleType=Short`.  (see [code](https://github.com/NCIOCPL/cgov-digital-platform/blob/ac18d429b62c5affa48fae64c731ca323df9095f/docroot/profiles/custom/cgov_site/modules/custom/pdq_cancer_information_summary/src/Plugin/rest/resource/PDQResource.php#L281)) 
  The CDR restricts the Short title to 64 characters.  
  Another optional `AltTitle` in the CDR document with the attribute of `TitleType=Navlabel` 
  is limited to 100 characters but this title is currently not used within Drupal.

  **Note**:  
  The left navigation label for a summary document in Drupal is not populated by the "Navlabel 
  title" in the CDR.  The content for the `nav_label` field is coming from the browser title 
  (see [code] (https://github.com/NCIOCPL/cgov-digital-platform/blob/ac18d429b62c5affa48fae64c731ca323df9095f/docroot/profiles/custom/cgov_site/modules/custom/pdq_cancer_information_summary/pdq_cancer_information_summary.module#L91)) unless
  the `field_navigation_label` is present.  This field is manually entered to modify the left nav
  label.  This value will override the default browser title if it exists.

* Card Title: browser title

  The **Card Title** is populated with the content of the browser title, meaning a modified 
  short title will update both, the browser title as well as the card title.

* cgov_list Title: node title
* Related Pages List Title (Related Resources): node title
* CTHP Guide Card PDQ Link: browser title
* CTHP Guide Card More Info: node title (though in practice, usually has an override title)
* Research Card (?): should be list title
